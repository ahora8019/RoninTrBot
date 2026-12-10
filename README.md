# RoninTrBot

<p align="center">
  <strong>A Python-first Telegram trading assistant built around validation and risk controls.</strong><br/>
  Market analysis · Strategy research · Paper trading · Controlled operations
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.11+"/>
  <img src="https://img.shields.io/badge/Telegram-Bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Bot"/>
  <img src="https://img.shields.io/badge/Exchange-LBank-1F6FEB?style=for-the-badge" alt="LBank"/>
  <img src="https://img.shields.io/badge/Execution-Paper%20Only-2EA44F?style=for-the-badge" alt="Paper trading only"/>
</p>

<p align="center">
  <a href="https://github.com/ahora8019/RoninTrBot">Repository</a> ·
  <a href="https://github.com/ahora8019/RoninTrBot/issues">Issues</a>
</p>

RoninTrBot is a staged Telegram-based trading assistant targeting LBank market data. Its engineering priorities are data integrity, deterministic analysis, risk isolation, reproducible validation, and operational safety.

> [!IMPORTANT]
> **Live trading is not enabled.** The current project is designed for read-only market data, research, backtesting, and paper/simulation workflows. Do not treat it as a production trading system or connect it to live capital.

## Project scope

| Stage | Focus |
| --- | --- |
| Foundation | Configuration, package structure, logging, errors, and tests |
| Telegram interface | Commands, owner/admin/member authorization, and safe settings |
| Market data | Read-only LBank OHLCV adapter and normalized candle data |
| Strategy engine | Multi-timeframe analysis, indicators, and regime-aware decisions |
| Risk engine | Position sizing, stop-loss/take-profit calculations, and hard limits |
| Validation | Unit tests, backtesting, out-of-sample and walk-forward analysis, paper trading |
| Release readiness | Deployment configuration, secret review, and operational checks |

Each stage must meet its acceptance criteria before the next stage is considered ready.

## Current engineering boundaries

- Python is the primary implementation language.
- LBank is the initial exchange target; supported endpoints must be verified against current official documentation.
- Market-data access is read-only.
- No live order placement is part of the current approved scope.
- Strategy decisions pass through a centralized risk layer.
- Paper execution is isolated from real exchange execution.
- API credentials and bot tokens are supplied through environment variables or a secret manager, never committed to Git.

## Development

Create and activate a virtual environment:

```bash
python3 -m venv .venv
. .venv/bin/activate
```

Install dependencies:

```bash
pip install -e '.[test]'
```

Run the test suite:

```bash
python -m pytest
```

Check the Worker JavaScript:

```bash
node --check workers/ronin-panel/worker.js
node --check workers/ronin-panel/analysis.js
```

For the reproducible dependency path:

```bash
pip install -r requirements-lock.txt
pip install -e . --no-deps
```

## Deployment

The Telegram control-panel Worker has a versioned implementation under `workers/ronin-panel/`. Deployment is handled through the repository's GitHub Actions workflow and requires the appropriate Cloudflare secrets:

- `CLOUDFLARE_API_TOKEN`
- `CLOUDFLARE_ACCOUNT_ID`

Post-deployment checks are documented in `scripts/smoke_test.py`. Review the deployment and rollback guides under `docs/deployment/` before operating an environment.

## Security

- Never commit Telegram bot tokens, exchange credentials, or Cloudflare secrets.
- Keep exchange access read-only unless a separately reviewed scope explicitly changes.
- Do not enable live execution as a workaround for incomplete validation.
- Keep logs free of credentials and sensitive account data.
- Require explicit approval for deployment or any change to execution permissions.

## Documentation

Architecture and deployment decisions are maintained under `docs/`. The README describes the intended project boundaries; implementation details and current operational state should be verified against source code, tests, and deployment records.

---

<p align="center">
  <sub>Research first. Validate rigorously. Keep execution controlled.</sub>
</p>
