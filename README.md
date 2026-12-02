# Autonomous Equity Trading Platform

An ML-driven, risk-first paper-trading platform that ranks US equities, enforces strict risk rules, and runs hands-free every trading day.

> **Paper trading only.** There is no real-money or live-broker code in this project. Nothing here is financial advice.

![Python](https://img.shields.io/badge/python-3.11-blue)
![scikit-learn](https://img.shields.io/badge/ML-scikit--learn%20%7C%20XGBoost-orange)
![React](https://img.shields.io/badge/dashboard-React%20%2B%20FastAPI-61dafb)
[![tests](https://github.com/praneeth-hari/Autonomous-Equity-Trader/actions/workflows/tests.yml/badge.svg)](https://github.com/praneeth-hari/Autonomous-Equity-Trader/actions/workflows/tests.yml)

## Goal

**Do not lose money.** Break-even is acceptable and profit is a bonus. When in doubt the system stays in cash.

The frozen V1 strategy trails SPY buy-and-hold in historical walk-forward tests (see [V1_FREEZE_REPORT.md](V1_FREEZE_REPORT.md)). Forward paper trading exists to measure the strategy honestly, not to prove it works.

---

## What it does

Every trading day the pipeline:

1. Pulls market data (Yahoo Finance, with a fallback provider) and **validates** it before anything uses it
2. Computes scale-invariant technical features (trend, momentum, RSI, MACD, volatility, volume, relative strength vs SPY)
3. Scores each stock with an ML model: *probability the stock rises more than 1% over the next 5 trading days*
4. Adjusts scores with news sentiment, earnings proximity, sector rotation and macro regime
5. Runs everything through a **risk engine** with veto power (stop-loss, take-profit, position cap, cash reserve, market regime filter)
6. Simulates fills with transaction costs and slippage, stores everything in a database, and shows it on a local web dashboard

## Key features

- **Leakage-safe ML**: features use only past data, labels are isolated per ticker, and a 5-day embargo gap separates train and test sets. Adversarial leakage tests are part of the suite.
- **Honest evaluation**: walk-forward validation across 2021 bull, 2022 bear, 2023 rebound and 2024 late-cycle regimes. Reports edge over the base rate, flags small samples (N < 30), and raises an alarm on "too good to be true" metrics.
- **Risk engine with veto power**: -8% stop-loss, +15% take-profit, signal exit below 0.45, max 3 positions, 15% cash reserve, minimum trade size.
- **Market regime filter**: no new buys when SPY is below its 200-day moving average, plus crash circuit breakers (SPY -5% in 5 days or -10% in 20 days).
- **Intelligence layers**: VADER news sentiment, earnings blackout windows, sector rotation ranking, and FRED macro indicators.
- **Explainability and monitoring**: SHAP explanations on demand (the stock page asks for one) and PSI-based model drift alarms that cut position size or pause buying.
- **Human-in-the-loop promotion**: models are never auto-promoted; a person reviews the evaluation report and runs the promotion step.
- **Hands-off operation**: Windows Task Scheduler jobs for the daily run, a morning health check, and a daily status digest, with missed-run detection.
- **Data validation gate**: rejects impossible prices and volatility-based price spikes (V1 has no volume check, so a real earnings gap can be rejected; see [docs/DATA_GATE_REVIEW.md](docs/DATA_GATE_REVIEW.md) and the two optional fixes), and warns about missing trading days using the real NYSE calendar.
- **Storage**: SQLAlchemy repository layer with SQLite by default and PostgreSQL by changing one setting.

## Architecture

```mermaid
flowchart LR
    A[Market data<br/>yfinance + fallback] --> B[Validation gate]
    B --> C[Feature engineering<br/>15+ features]
    C --> D[Active ML model<br/>P rise &gt; 1% in 5d]
    D --> E[Intelligence layers<br/>sentiment / earnings / sector / macro]
    E --> F[Ranking]
    F --> G[Risk engine<br/>veto power]
    G --> H[Portfolio allocation]
    H --> I[Paper broker]
    I --> J[(Database)]
    J --> K[Read-only API] --> L[React dashboard]
```

## Strategy parameters

All defaults live in `config/settings.py` and can be overridden through `.env`.

| Parameter | Default |
|---|---|
| Starting capital | $10,000 (paper) |
| Prediction horizon / win threshold | 5 trading days / +1% |
| Buy bar / signal exit | P ≥ 0.60 / P < 0.45 |
| Stop-loss / take-profit | -8% / +15% |
| Max positions / cash reserve | 3 / 15% |
| Simulated cost per trade | 0.2% |
| Regime filter | SPY 200-day moving average |
| Universe | 25 large-cap US stocks across 8 sectors, benchmark SPY |

## Tech stack

| Area | Tools |
|---|---|
| Language | Python 3.11 |
| Data | pandas, numpy, yfinance, Alpha Vantage, exchange_calendars (NYSE), pandera |
| ML | scikit-learn (HistGradientBoosting, Logistic Regression), XGBoost, SHAP, Optuna |
| NLP / alerts | VaderSentiment, python-telegram-bot, Ollama (local LLM chatbot and sentiment) |
| Storage | SQLAlchemy, SQLite / PostgreSQL |
| Dashboard | React, Vite, TypeScript, Tailwind, Recharts; read-only FastAPI backend |
| Scheduling | Windows Task Scheduler (PowerShell), APScheduler |
| Config / tests | pydantic-settings, python-dotenv, pytest |

## Project structure

```
Autonomous-Equity-Trader/
├── config/          # Central settings (the only place env vars are read)
├── src/
│   ├── data/        # Market data fetching + validation gate
│   ├── features/    # Feature engineering
│   ├── ml/          # Dataset/labels, training, walk-forward evaluation
│   ├── ranking/     # Opportunity ranking and conviction tiers
│   ├── risk/        # Risk engine (stops, caps, regime filter)
│   ├── portfolio/   # Order sizing and fee accounting
│   ├── trading/     # Paper broker
│   ├── backtest/    # Day-by-day backtesting engine
│   ├── pipeline/    # Daily pipeline orchestrator and scheduler
│   ├── api/         # FastAPI layer for the dashboard (reads only; one POST asks the local chatbot)
│   ├── services/    # UI-free data access, plus the Yahoo Finance market service
│   ├── llm/         # Local Ollama client (chatbot and sentiment)
│   ├── chatbot/     # Portfolio question answering on top of the local model
│   ├── intelligence/# News sentiment, earnings, sector and macro layers
│   ├── screening/   # Long-term fundamentals screener
│   ├── ops/         # Pre-flight check, backups, secret scan, data audits
│   ├── alerts/      # Telegram alerts, watchdog, dead man's switch heartbeat
│   └── db/          # ORM models and repository layer
├── web/             # React dashboard (Vite + TypeScript + Tailwind)
├── docs/            # Architecture, plan, audit and roadmap (docs/history holds older phase-by-phase guides)
├── tests/           # pytest suite
├── data/            # Raw snapshots, processed data, trained models (git-ignored)
└── reports/         # Generated reports
```

## Getting started

### Prerequisites
- Python 3.11
- Windows is recommended for the scheduler scripts (`.bat` / `.ps1`). The core pipeline and API run anywhere Python does. The dashboard also needs Node.js.

### Install

```bash
git clone https://github.com/praneeth-hari/Autonomous-Equity-Trader.git
cd Autonomous-Equity-Trader

python -m venv .venv
.venv\Scripts\activate          # macOS/Linux: source .venv/bin/activate

pip install -r requirements.txt
cp .env.example .env            # Windows: copy .env.example .env
```

Edit `.env` to set your capital, tickers and thresholds. Optional keys:

| Variable | Used for |
|---|---|
| `FRED_API_KEY` | Live macro indicators (free at fred.stlouisfed.org) |
| `ALPHA_VANTAGE_API_KEY` | Fallback market data provider |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | Telegram alerts |
| `ALERT_EMAIL_*` | Email alerts |

Without the optional keys the system degrades gracefully and skips that layer.

### Run

```bash
python -m src.pipeline.scheduler --force   # run the daily pipeline once
pytest                                     # run the test suite
```

Dashboard (two terminals; both local only):

```powershell
# 1. From the project root: the read-only API
python -m uvicorn src.api.app:app --host 127.0.0.1 --port 8000

# 2. From the web folder: the React app, then open http://127.0.0.1:5173
cd web; npm install; npm run dev
```

Pages: **Dashboard** (a ticker hero, movers, and where the model stands), **Markets** (index ETFs, top movers, a volume-weighted heatmap), **Watchlist** (a watchlist and a browser-only practice portfolio), **Stock** (any ticker: candles or line, 20-bar average, volume, RSI, MACD, an SPY overlay, intervals from 5 minutes to 1 month, and headlines), and an **Account** menu with the paper account's overview, portfolio, trades, performance, signals, backtests and the chatbot. There is a light and a dark theme, and Ctrl+K opens ticker search.

Prices for any ticker come from Yahoo Finance through the local API and may be delayed. Only ticker symbols leave your computer. Frontend tests: `cd web; npm test`.

The Chatbot page needs the Ollama app running with a Llama 3.1 8B model (`OLLAMA_MODEL`); everything stays on your computer.

If your `.env` points `DATABASE_URL` at a cloud database that is unreachable, set it for the API terminal, for example `$env:DATABASE_URL="sqlite:///data/processed/trader.db"`.

Windows helper scripts: `run_trader.bat` (daily run with logging), `run_daily_status.bat`, `run_health_check.bat`, `run_retrain.bat`, `run_weekly_summary.bat`, and `setup_task_scheduler.ps1` (schedule the daily run).

### Automate (Windows)

```powershell
powershell -ExecutionPolicy Bypass -File .\setup_task_scheduler.ps1
```

This registers the daily run (Mon-Fri 5:00 PM), a 9:00 AM health check, a startup health check, and a 6:00 PM status digest, plus the monthly retrain and weekly summary. If an older version of this script left an `AI-Stock-Trader-Dashboard.lnk` shortcut in your Windows Startup folder, delete just that file. Do not run `remove_task_scheduler.ps1` for this: it removes every task above. Remove them with `remove_task_scheduler.ps1`.

## Operations

The nightly run (`run_trader.bat`) does these steps in order, and tells you on Telegram when something goes wrong:

1. **Environment check** (`python -m src.ops.envcheck`): packages, the frozen model's predictions, the database, disk and memory. A failure stops the run and alerts you.
2. **Backup** (`python -m src.ops.backup create`): a verified copy of the database before the run changes it; the newest 14 are kept. Test one with `python -m src.ops.backup restore-test`.
3. **The trading cycle.** A crash, a halt (kill switch) or a missed run sends an alert; the morning health check also alerts.

Open-source tools in use: `exchange_calendars` (the real NYSE calendar for the data check), `QuantStats` (`python -m src.reports.tearsheet` writes a performance report against SPY, once there are 30 days of history), `pandera` (declared rules for stored prices, checked by `python -m src.ops.data_audit`), `skops` (`python -m src.ops.model_safe export` makes a copy of the frozen model that cannot run code when loaded, and `verify` checks it reproduces the frozen predictions), `ruff` and `pip-audit` (`requirements-dev.txt`), `gitleaks` (runs on GitHub; config in `.gitleaks.toml`) and `Playwright` (`cd web; npm run e2e` runs browser tests against a mock API).

Other tools: `check_all.ps1` runs the pre-push gate (secret scan, environment check, tests, web build); `python -m src.ops.secret_scan` looks for secrets; `python -m src.ops.gate_review` reports what the data check rejects (see `docs/DATA_GATE_REVIEW.md`). `requirements.lock.txt` holds the exact tested versions.

**Dead man's switch (you set this up once):** alerts sent by this PC cannot fire when the PC is off. Create a free check at healthchecks.io, set its schedule to the weekday run time with a generous grace period, and put its ping URL in `.env` as `HEALTHCHECK_PING_URL`. The nightly run then pings it at the start and the end, and the service messages you if a ping does not arrive. Only a few words ("exit code 0") leave the machine; with no URL it does nothing.

Optional human approval of buys is off by default. Set `HUMAN_APPROVAL_REQUIRED=true` in `.env` to make each buy wait for your decision on the Approvals page (no decision means no buy; sells are never held back). The kill switch on the same page halts the whole run, including stop-losses, so use it deliberately.

## Results

Historical tuning has stopped. No configuration showed a durable edge over SPY. Final benchmark for the configured strategy (2-year walk-forward, net of 0.2% per trade; optimistic, real results likely worse):

| Period | Frozen strategy (CAGR / max DD / Sharpe) | SPY buy & hold | SPY only when ≥ 200-day SMA |
|---|---|---|---|
| 2007–2016 | 1.09% / −20.7% / 0.18 | 4.66% / −56.5% / 0.32 | 3.56% / −21.1% / 0.37 |
| 2017–2026 | 1.26% / −31.4% / 0.19 | 13.40% / −34.1% / 0.78 | 7.83% / −25.1% / 0.69 |

- The strategy trails SPY buy-and-hold across both test periods. Forward results will probably trail SPY. The purpose of forward trading is to measure, not to prove.
- **TSLA dependence:** TSLA was 32–35% of the strategy's trades. Excluding TSLA, the strategy lost money in both periods (−$1,959 and −$703).
- **Method vs. model file:** The historical figures test the walk-forward method (a new model every 6 months). They do not test the exact frozen model file, which was trained on 2019–2023 data and can't be honestly backtested over those years. Forward trading is the first real test of this file.

## Documentation

- [docs/PROJECT_PLAN.md](docs/PROJECT_PLAN.md): master plan and locked decisions
- [docs/ENGINEERING_RULES.md](docs/ENGINEERING_RULES.md): always-on engineering rules
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md): how the pieces fit together and what runs each night
- [docs/ENGINEERING_AUDIT.md](docs/ENGINEERING_AUDIT.md) and [docs/ENGINEERING_ROADMAP.md](docs/ENGINEERING_ROADMAP.md): honest review of the project and the upgrade plan
- [docs/DATA_GATE_REVIEW.md](docs/DATA_GATE_REVIEW.md): what the data check does to the stock universe
- [PROJECT_STATUS.md](PROJECT_STATUS.md): current state, incidents and next steps
- [docs/history/](docs/history/): the original phase-by-phase guides (written before the React app; kept for the record)
- [V1_FREEZE_REPORT.md](V1_FREEZE_REPORT.md): frozen V1 configuration and benchmark results

> **Note:** trading on GitHub Actions is disabled in V1 (this PC's scheduled task is the only runner). The old Supabase and secrets walkthrough is kept in [docs/history/GITHUB_SETUP.md](docs/history/GITHUB_SETUP.md).

## Disclaimer

This software is for educational and research purposes only. It does not place real trades and is not financial advice. Past performance, simulated or otherwise, does not predict future results.

## Author

Built by [@praneeth-hari](https://github.com/praneeth-hari).

## License

Released under the [MIT License](LICENSE).

## Status

V1 is frozen for forward paper trading. Real-money trading is out of scope until the checklist in [docs/PROJECT_PLAN.md](docs/PROJECT_PLAN.md) section 12 is satisfied.
