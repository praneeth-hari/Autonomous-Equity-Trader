# Architecture

Short map of how the system fits together. Rules: `docs/ENGINEERING_RULES.md`; plan: `docs/PROJECT_PLAN.md`;
frozen configuration: `V1_FREEZE_REPORT.md`. This is a paper-trading system: simulated money, no broker.

## Nightly flow

Windows Task Scheduler (Mon-Fri 03:30, background/S4U) runs `run_trader.bat`:

1. heartbeat ping (optional, `HEALTHCHECK_PING_URL`)
2. environment pre-flight (`src.ops.envcheck`)
3. database backup (`src.ops.backup`, optional second copy via `BACKUP_MIRROR_DIR`); a backup failure alerts but the run continues
4. pipeline (`src.pipeline.scheduler` -> `src/pipeline/daily_pipeline.py`)
5. heartbeat, watchdog alert, log cleanup

Exit codes: 0 ok, 2 degraded, 3 halted, anything else failed.

## Pipeline stages (strict order)

| # | Stage | Module |
|---|-------|--------|
| 1 | Fetch market data | `src.data.market_data` |
| 2 | Validation gate (bad stocks are skipped and logged) | `src.data.validation` |
| 3 | Features | `src.features.engineer` |
| 4 | Frozen model, ranking | `src.ranking.ranking` (`data/models/active_model.joblib`) |
| 5 | Load portfolio state | `src.trading.paper_broker` / DB |
| 6 | Risk engine: exits, sizing, vetoes | `src.risk.risk_engine` |
| 7 | Allocation into orders | `src.portfolio.portfolio` |
| 8 | Paper broker fills (next open, 0.2% cost) | `src.trading.paper_broker` |
| 9 | Snapshot and persistence | SQLite `data/processed/trader.db` |

The orchestrator makes no trading decisions itself. The model never reaches the broker directly: the risk engine
sits between them and can veto any trade. Decisions use the prior close; fills happen at the next open (lag rule).

## Read side

SQLite -> `src/services` -> FastAPI (`src/api`, 127.0.0.1:8000) -> React/Vite app (`web/`, 127.0.0.1:5173).
The API accepts only local hosts (`TrustedHostMiddleware`); write routes (approvals, kill switch, chat) also require
the local-UI headers. Endpoints: status, overview, portfolio, performance, trades, signals, backtests, health,
market data, approvals, kill switch, chat.

## Other parts

- `config/settings.py`: the only place that reads environment and secrets.
- `src/backtest`: backtester (includes the SPY buy-and-hold known-answer test).
- `src/ops`: backups, pre-flight, health checks. `src/alerts`: Telegram alerts.
- `tests/`: pytest suite; tests run against a copy of the database and a guard blocks writes to the production one.
- CI: `.github/workflows/tests.yml` (backend on Windows, dependency audit, secret scan, web).

## Older documents

Phase-by-phase build guides live in `docs/history/`. They describe how the system was built, not its current state.
