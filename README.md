<div align="center">

# Strategy Research Platform

**A hobby-scale research platform for people who are interested in trading. Describe a strategy, backtest it on historical data, and watch the results stream in live. Built to learn and to experiment, not to run real money.**

[![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://postgresql.org)
[![Next.js](https://img.shields.io/badge/Next.js_15-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org)
[![React](https://img.shields.io/badge/React_19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
[![WebSocket](https://img.shields.io/badge/WebSocket-010101?style=for-the-badge&logo=socket.io&logoColor=white)](#architecture)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

[**🚀 Live Demo**](https://strategy-research-terminal.vercel.app) · [**Architecture**](#architecture) · [**Features**](#features) · [**Getting Started**](#getting-started) · [**Tech Stack**](#tech-stack) · [**API Reference**](#api-reference)

</div>

---

## Overview

The **Strategy Research Platform** is a quantitative backtesting and simulation system composed of three highly-integrated components:
1. **[Market Data Pipeline](https://github.com/khushal0811/Backtester-Oriented-Market-Data-Pipeline)**: Standardizes and stores historical market data and corporate actions (dividends).
2. **[Event-Driven Backtesting Engine](https://github.com/khushal0811/Event-Driven-Backtesting-Engine)**: Runs lookahead-free historical simulations with realistic transaction cost profiles.
3. **[Strategy Research Terminal](https://github.com/khushal0811/strategy-research-terminal)**: Provides a web interface with real-time WebSocket streaming, PostgreSQL-backed session/run persistence, and LLM-powered strategy coding and reporting.

### Terminal Interface Preview

![Strategy Research Terminal Workspace](assets/Screenshot-1.jpg)

---




## Architecture

The system decouples data ingestion, execution logic, and presentation using an event-driven flow. Communication between backend services and the frontend dashboard utilizes REST APIs for configurations and WebSocket connections for real-time progress and trade streaming.

```mermaid
graph TB
    subgraph Frontend ["Frontend — Next.js 15 + React 19"]
        UI["Dashboard UI<br/>Zustand Store · Recharts"]
        Auth_Store["Auth Store<br/>Supabase session"]
    end

    subgraph Backend ["Backend — FastAPI + SQLAlchemy"]
        REST["REST API<br/>POST /api/backtest/run<br/>POST /api/llm/chat"]
        WS["WebSocket Server<br/>/ws/backtest/{run_id}"]
        VAL["Config Validator<br/>Pydantic Schema"]
        DB_Layer["Database ORM<br/>SQLAlchemy + Asyncpg"]
    end

    subgraph DB ["Database — PostgreSQL"]
        PG[("PostgreSQL DB<br/>Users · Runs · Trades · Reports")]
    end

    subgraph Engine ["Backtesting Engine — Event-Driven Python"]
        EQ["Event Queue (FIFO)"]
        STRAT["Strategies<br/>O(1) EMA/MACD/Trend"]
        OM["Order Manager<br/>Fixed · % · Risk-Based"]
        EXEC["Execution Engine<br/>Next-Bar / Slip / Comm"]
        PORT["Portfolio Tracker<br/>Cash · Positions · Trades List"]
    end

    subgraph Pipeline ["Market Data Pipeline"]
        ING["Ingestion<br/>yfinance (auto_adjust=True)"]
        NORM["Normalization<br/>Schema + UTC UTC timezone-aware"]
        STORE["Storage<br/>Apache Parquet"]
    end

    UI -->|"HTTP POST (Auth Headers)"| REST
    UI -->|"WebSocket"| WS
    REST --> VAL
    REST --> DB_Layer
    WS --> DB_Layer
    DB_Layer --> PG
    
    VAL -->|"Launch Thread"| EQ
    STORE -->|"Chronological stream"| EQ
    
    EQ --> STRAT --> OM --> EXEC --> PORT
    PORT -->|"Stream Updates"| WS
    PORT -->|"JSON Serialize"| DB_Layer

    style Frontend fill:#1a1a2e,stroke:#4361ee,color:#fff
    style Backend fill:#1a1a2e,stroke:#f72585,color:#fff
    style DB fill:#111,stroke:#4cc9f0,color:#fff
    style Engine fill:#1a1a2e,stroke:#4cc9f0,color:#fff
    style Pipeline fill:#1a1a2e,stroke:#7209b7,color:#fff
```

### Complete Backtest Workflow

1. **Configure & Authenticate**: The user signs in with Supabase Auth (Google, GitHub, or email and password). The browser holds the Supabase session and sends its access token to the API. The React client loads their profile settings, containing custom transaction cost rules (commission rates and slippage models).
2. **Strategy Translation**: The user describes a strategy in natural language. The backend calls Groq (the key never reaches the browser; requests are signed-in only and rate-limited per user) and resolves this into a structured JSON configuration representing one of 10 built-in strategies.
3. **Configuration Submission**: The client dispatches a `POST /api/backtest/run` request with the Supabase access token in the `Authorization` header. The backend validates the parameters and ensures the symbol data exists in the Parquet store (fetching it on-demand via `yfinance` if missing).
4. **Execution Loop & Streaming**: The server registers the backtest in the database, establishes a WebSocket connection, and executes the engine in a small, fixed-size thread pool (`BACKTEST_MAX_CONCURRENT`, default 2). If the server is full the client is told to retry shortly. The engine streams chronological market events, dividend events, and trade executions back to the client.
5. **State Persistence**: On simulation completion, the final metrics, complete trade log (Execution Blotter), and an AI-generated performance report are serialized and saved to PostgreSQL.
6. **Restoration**: The user can access the Run History panel to load any historical run, re-hydrating the charts, metrics, and Execution Blotter directly from the database.

---

## Features

### ⚡ Optimized Quantitative Engine
* **Incremental O(1) Indicators**: Key technical indicator strategies (such as MACD and Trend Following) compute values incrementally by maintaining state from the previous bar rather than recalculating the entire historical series, reducing execution time complexity from $O(n^2)$ to $O(1)$.
* **Lookahead-Free Execution**: Built-in option for next-bar pricing (`next_bar_pricing=True`) ensures signals generated at the close of bar $t$ are filled at the open of bar $t+1$, preventing execution lookahead bias.
* **Realistic Transaction Cost Profiles**: Incorporates custom user-defined commission structures (fixed per trade or percentage-based) and slippage models (fixed dollar offsets or percentage spreads).

### Accounts & Persistence
* **Supabase Auth**: Sign-in is handled entirely by Supabase (Google, GitHub, email and password). The backend never sees a password: it only verifies Supabase's signed access tokens against the project's public keys (JWKS).
* **PostgreSQL + Alembic**: Relational storage using `SQLAlchemy` and `asyncpg`, with schema changes applied as versioned Alembic migrations on startup to persist run metadata, complete trade execution logs (JSON-serialized), and markdown-formatted AI analysis reports.
* **Run Restoration & Rehydration**: Allows loading any past simulation run from history, fully populating the equity curves, drawdown timelines, rolling Sharpe ratios, and the interactive Execution Blotter.

### 📊 Real-Time Interactive UI
* **WebSocket Progress Tracking**: Renders simulation progress bar-by-bar, eliminating the lag associated with polling APIs.
* **Live Dashboards**: Renders responsive charts (Recharts) for equity curves, drawdown analysis, and rolling Sharpe ratios.
* **Refined Precision & Date Presentation**: Clean formatting displaying full-precision dates (including years) and accurately scaled benchmark analytics (Alpha percentages normalized by 100).
* **Natural Language Copilot**: Translates simple prompts into validated backtesting parameters using Groq, served through the FastAPI backend.

---

## Repository Structure

```
strategy-research-platform/
├── Backtester-Oriented-Market-Data-Pipeline/   # Data ingestion & storage
│   ├── market_data/
│   │   ├── api.py                              # Data access interface
│   │   ├── ingestion.py                        # yfinance downloader
│   │   ├── normalization.py                    # Schema cleaner & UTC parser
│   │   ├── storage.py                          # Parquet file manager
│   │   └── events.py                           # Event generator (Market/Dividend)
│   └── scripts/fetch_data.py                   # CLI data downloader
│
├── Event-Driven-Backtesting-Engine/            # Simulation core
│   ├── engine/
│   │   ├── engine.py                           # FIFO queue orchestrator
│   │   ├── strategy.py                         # O(1) indicators and strategies
│   │   ├── portfolio.py                        # Position, cash & trade tracking
│   │   ├── execution.py                        # Commission & slippage engines
│   │   ├── order_manager.py                    # Risk-based and fixed position sizing
│   │   └── metrics.py                          # Sharpe, Drawdown, Alpha formulas
│   └── run_backtest.py                         # CLI backtest script
│
├── strategy-research-terminal/                 # Web interface & backend API
│   ├── backend/
│   │   ├── main.py                             # FastAPI startup & websocket endpoint
│   │   ├── config.py                           # System path and env loader
│   │   ├── db/                                 # PostgreSQL schemas & sessions
│   │   ├── auth/                               # Supabase token verification & user profile
│   │   ├── llm/                                # Groq proxy (signed-in, rate-limited)
│   │   ├── alembic/                            # Database migrations
│   │   └── runs/                               # Run schemas & data validation
│   └── frontend/
│       ├── app/                                # Next.js pages
│       ├── components/                         # Charts, Blotter, inputs, reports
│       ├── hooks/                              # useBacktest & useWebSocket hooks
│       └── store/                              # Zustand terminal store
│
├── pyproject.toml                              # Root tool configurations
└── README.md                                   # Monorepo documentation
```

---

## Getting Started

### Prerequisites

* Python 3.9+
* Node.js 18+
* PostgreSQL running locally (default database: `strategy_terminal`)

---

### Step 1: Clone the Repository

Clone the project along with its submodules:
```bash
git clone --recurse-submodules https://github.com/khushal0811/strategy-research-platform.git
cd strategy-research-platform
```

---

### Step 2: Database Setup (Supabase)

The backend uses a hosted Postgres database. Supabase's free tier is enough.

1. Create a project at supabase.com. Save the database password you set.
2. Open Project Settings, then Database, then Connection string, and copy the
   **Session pooler** string. It looks like:

   ```
   postgresql://postgres.<project-ref>:<password>@aws-0-<region>.pooler.supabase.com:5432/postgres
   ```

3. Use that value as `DATABASE_URL` in the backend `.env` (step 3) and in the Render
   dashboard (see "Deploying the backend"). The session pooler is recommended for a
   long-running server; the transaction pooler on port 6543 also works.
4. The schema is managed with Alembic. Pending migrations are applied automatically
   when the backend starts, so there is nothing to run by hand. To change the schema,
   edit `db/models.py`, then from `backend/` run
   `alembic revision --autogenerate -m "what changed"`, review the generated file in
   `alembic/versions/`, and commit it. The first revision is safe to run against a
   database that already has the tables.

The app connects over TLS and disables asyncpg's prepared-statement cache, so both
Supabase pooler modes work without extra configuration.

---

### Step 3: Configure and Launch the Backend

1. Navigate to the backend directory and set up a virtual environment:
   ```bash
   cd strategy-research-terminal/backend
   python -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

2. Create a `.env` file in `strategy-research-terminal/backend/.env`:
   ```env
   # Submodule Path Configuration
   DATA_DIR=/path/to/Backtester-Oriented-Market-Data-Pipeline/data
   ENGINE_PATH=/path/to/Event-Driven-Backtesting-Engine
   PIPELINE_PATH=/path/to/Backtester-Oriented-Market-Data-Pipeline

   # Persistence and sign-in verification
   DATABASE_URL=postgresql://postgres.<project-ref>:<password>@aws-0-<region>.pooler.supabase.com:5432/postgres
   SUPABASE_URL=https://<project-ref>.supabase.co

   # Strategy copilot. This key lives only on the backend.
   GROQ_API_KEY=your_groq_api_key_here
   ```

3. Start the FastAPI development server:
   ```bash
   uvicorn main:app --reload --port 8000
   ```

---

### Step 4: Configure and Launch the Frontend

1. Navigate to the frontend directory and install dependencies:
   ```bash
   cd ../frontend
   npm install
   ```

2. Create a `.env.local` file in `strategy-research-terminal/frontend/.env.local`:
   ```env
   NEXT_PUBLIC_API_URL=http://127.0.0.1:8000
   NEXT_PUBLIC_WS_URL=ws://127.0.0.1:8000
   NEXT_PUBLIC_SUPABASE_URL=https://<project-ref>.supabase.co
   NEXT_PUBLIC_SUPABASE_ANON_KEY=<anon-key>
   ```

3. Run the development server:
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.

---

### Step 5: Fetch Base Market Data

Download historical market data for the assets you wish to backtest using the pipeline command:
```bash
cd ../../Backtester-Oriented-Market-Data-Pipeline
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python scripts/fetch_data.py --symbols AAPL,MSFT,SPY --start 2020-01-01 --end 2026-01-01 --dividends
```

---

### Step 6: Verify the System

Run the engine test suite to ensure the system is functional:
```bash
cd ../Event-Driven-Backtesting-Engine
source .venv/bin/activate
.venv/bin/pytest tests/ -v
```
All **126 tests** should pass.

---

## API Reference

### User Account
Sign-up and sign-in are handled by Supabase Auth in the browser (there are no
register or login endpoints on this API). Every endpoint below that needs a user takes
the Supabase access token as `Authorization: Bearer <token>`.

* `GET /auth/me` — The signed-in user's profile and cost settings.
* `PUT /auth/costs` — Update commission and slippage defaults.

### Strategy Copilot
* `POST /api/llm/chat` — Groq chat completion. Sign-in required, rate-limited per user.
* `GET /api/llm/status` — Whether the server has a Groq key configured.

### Run History
* `GET /api/runs/` — The user's saved runs.
* `GET /api/runs/{run_id}` — Metrics, equity curve, trades and report for one run.
* `PATCH /api/runs/{run_id}/report` — Save the AI report on one of your own runs.
* `DELETE /api/runs/{run_id}` — Delete one of your own runs.

### Backtest Configuration & Data
* `GET /api/data/symbols` — Get a list of all locally available assets.
* `GET /api/data/info/{symbol}` — Query asset data boundaries, check if dividends exist, and validate ticker existence.
* `POST /api/backtest/run` — Submit backtest configuration, fetch missing data on-demand, register run, and return a unique `run_id`.

### WebSocket Connection
* `WS /ws/backtest/{run_id}` — Streams progress, live trades, dividends and final metrics. The first message the client sends must be `{"type": "auth", "token": "<access token>"}` (or `null` token to run as a guest, which is not saved). The token is sent in that message and never in the URL, because URLs get written to proxy and browser logs.

---

## Design Principles

* **Strict Event-Driven Flow**: No vector shortcuts. Each historical price bar or dividend action is queued as an event, processed by the strategy, routed to the order manager, and executed sequentially.
* **Lookahead Protection**: Guarantees simulations are lookahead-free. Supports filling orders using next-bar pricing configurations.
* **State Optimization**: High performance is maintained even on long datasets by keeping running mathematical states for rolling indicators.
* **Cohesive Synchronization**: A WebSocket bridge links synchronous Python engine threads to asynchronous API queues, updating the Next.js client seamlessly.

---

## Known limitations

This is a learning and hobby project, and it is honest about what it is not.

* **Data comes from Yahoo Finance via `yfinance`.** That is an unofficial source. It can rate-limit or block cloud IP ranges, and its data can change without notice. Prices are stored split-adjusted but not dividend-adjusted, and dividends are credited as cash by the engine, so they are counted once.
* **One server, a few runs at a time.** The engine is CPU-bound Python running in a small thread pool, so concurrent runs share one core's worth of work (the GIL). The backend caps concurrent runs and asks extra users to retry. Scaling further would mean a process pool or a job queue, which this project does not have.
* **A run is tied to its browser connection.** Live results stream over one WebSocket from one server. If you close or refresh the tab mid-run, the run stops and is not saved. A run is saved to your history only when it finishes.
* **Market data is a cache on local disk.** On Render the disk is wiped on every redeploy, so symbols are re-downloaded. Parquet writes are locked and atomic, so concurrent requests cannot corrupt a file.
* **Fills ignore liquidity.** Orders fill at the next bar's open plus your slippage setting, with no volume limit or market impact. That is fine for large, liquid tickers and unrealistic for thinly traded stocks.
* **Long-only, daily-first.** The engine does not short. Intraday intervals work and are annualized correctly, but they have had less testing.

---

## License

MIT — see [LICENSE](LICENSE).

---

## Deploying the backend (Render)

The Docker image bundles all three repos, so one service runs the API, the engine, and
the data pipeline.

1. Create a Web Service from this repo. Render picks up `render.yaml`, which sets
   `DATA_DIR`, `ENGINE_PATH`, and `PIPELINE_PATH`.
2. Add these environment variables in the Render dashboard:

   | Variable | Value |
   | --- | --- |
   | `DATABASE_URL` | The Supabase connection string from Step 2 |
   | `SUPABASE_URL` | `https://<project-ref>.supabase.co` |
   | `CORS_ORIGINS` | The frontend origin, for example `https://strategy-research-terminal.vercel.app` |
   | `GROQ_API_KEY` | Groq key for the strategy copilot (backend only) |
   | `GROQ_MODEL` | Optional. Defaults to `openai/gpt-oss-120b` |

3. Deploy, then check `/health` returns `{"status":"ok"}`. On the first start the
   backend applies its Alembic migrations to Supabase and logs `[db] host=... ssl=require`.
4. The frontend needs `NEXT_PUBLIC_API_URL` and `NEXT_PUBLIC_WS_URL` pointing at this
   service, plus the two public Supabase values, all set on Vercel.

---

## Authentication (Supabase Auth)

Sign-in is handled by Supabase, with Google and GitHub as providers. The frontend gets
a session from `supabase-js`; the backend verifies the access token against the
project's public keys and maps it to a local user row that holds the cost settings.
Sign-in is optional: the terminal works without an account, but runs are only saved
when signed in. Accounts can use email and password (with confirmation by email),
Google, or GitHub. The sign-in page also offers a password reset flow that emails a
link to `/reset-password`.

### 1. Create the OAuth apps

Google:

1. In the Google Cloud console, go to APIs and Services, then Credentials.
2. Create Credentials, then OAuth client ID, then Web application.
3. Authorized redirect URI: `https://<project-ref>.supabase.co/auth/v1/callback`
   (the Supabase callback, not the app URL).
4. Copy the Client ID and Client Secret.

GitHub:

1. Go to github.com/settings/developers, then New OAuth App.
2. Homepage URL: `https://strategy-research-terminal.vercel.app`
3. Authorization callback URL: `https://<project-ref>.supabase.co/auth/v1/callback`
4. Copy the Client ID and Client Secret.

### 2. Enable the providers in Supabase

1. Authentication, then Providers: turn on Google and GitHub and paste each Client ID
   and Secret.
2. Authentication, then URL Configuration:
   - Site URL: `https://strategy-research-terminal.vercel.app`
   - Redirect URLs: add these four, so sign-in and password reset both come back to
     the right page:
     - `https://strategy-research-terminal.vercel.app/terminal`
     - `https://strategy-research-terminal.vercel.app/reset-password`
     - `http://localhost:3000/terminal`
     - `http://localhost:3000/reset-password`

### 3. Set the environment variables

Backend, on Render: `SUPABASE_URL`, `DATABASE_URL`, `CORS_ORIGINS`, `GROQ_API_KEY`.

Frontend, on Vercel:

| Variable | Value |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | `https://<project-ref>.supabase.co` |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | the anon public key (Project Settings, API) |
| `NEXT_PUBLIC_API_URL` | the Render service URL |
| `NEXT_PUBLIC_WS_URL` | the same URL with `wss://` |
