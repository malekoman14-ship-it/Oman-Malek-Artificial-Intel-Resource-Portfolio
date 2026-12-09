# Phase 04 – System Integration

## Top-5 Mega-Cap Rebalancing Engine

**Course:** ITAI 2277 | Fall 2026  
**Portfolio:** Oman Malek

## Overview

Phase 04 integrates the previous data and model development phases into an interactive Streamlit prototype with portfolio optimization, simulated rebalancing, historical replay, model comparison, SQLite audit history and automated testing. The fixed stock universe is NVDA, AAPL, GOOGL, MSFT and AMZN, selected as of late August 2026. The dashboard never submits brokerage orders; the separate CLI supports paper trading and defaults to dry-run.

## Architecture

```mermaid
flowchart TD
 A[Yahoo Finance or synthetic data] --> B[Historical expected returns and Ledoit-Wolf covariance]
 B --> C[Max-Sharpe optimization]
 C --> D[Apply 7 percent cash buffer]
 D --> E[Compare holdings and target weights]
 E --> F{Drift exceeds 4 percentage points?}
 F -->|Yes| G[Simulated trade list]
 F -->|No| H[Hold positions]
 G --> I[SQLite run history]
 H --> I
```

## Configuration

| Parameter | Default |
|---|---|
| Lookback | 756 trading days |
| Stock allocation bounds | 5–40% of invested assets |
| Cash target | 7% |
| Whole-portfolio stock bounds after cash scaling | 4.65–37.2% |
| Drift threshold | More than 4 percentage points, excluding cash |
| Risk-free rate assumption | 4.5% |
| Estimated slippage | 5 basis points |
| Minimum trade | $50 |
| Scheduler | Hybrid: weekly calendar and weekday drift checks, dry-run |

## Dashboard Features

| Screen | Purpose |
|---|---|
| Overview & Rebalance | Enter holdings, view historical estimates, target allocations, drift and simulated buy/sell instructions. |
| Backtest Replay | Step through historical or synthetic data by week or month; autoplay, stop and reset; compare with equal-weight and display rebalance markers. |
| Backtest & Model | Compare six historical windows and show the experimental ML validation gate. |
| Run History | Save, expand and clear dashboard calculations; display CLI audit events from SQLite. |
| About & Methodology | Explain architecture, modules, methodology and security practices. |

The dashboard supports explicitly labeled synthetic offline data and Yahoo Finance historical data. The displayed expected return, volatility and Sharpe are historical-sample estimates, not forecasts.

## Source Code and Supporting Files

| File | Responsibility |
|---|---|
| config.py | Central universe, constraints, costs, environment settings and ML defaults. |
| data_feed.py | Adjusted historical prices, latest prices, missing-data checks and stale-data warnings. |
| optimizer.py | PyPortfolioOpt mean-variance optimization, Ledoit-Wolf covariance and cash scaling. |
| portfolio_state.py | Current weights, drift threshold, trade sizing and minimum-notional filter. |
| rebalance_engine.py | CLI cycle orchestration, broker interaction and SQLite audit serialization. |
| broker_alpaca.py | Alpaca adapter, dry-run handling and marketable limit orders. |
| scheduler.py | APScheduler calendar and threshold checks; dry-run by default. |
| backtest.py | Rolling historical simulation with cash accrual, turnover costs and rebalance flags. |
| features.py | 21/63-day volatility, 12-month momentum, drawdown and SPY beta. |
| forecaster.py | Experimental pooled Ridge and LightGBM return prediction and walk-forward evaluation. |
| robustness_check.py | Compare historical and ML strategies across six end dates. |
| dashboard_logic.py | Simulation adapter, synthetic prices, cached model results, replay and SQLite history. |
| dashboard.py | Five-screen Streamlit interface with Plotly charts. |
| main.py | Command-line entry point for checks, backtests and scheduling. |
| requirements.txt | Python dependencies and version ranges. |
| pytest.ini | Test discovery and import configuration. |
| run.sh | Virtual environment setup and dashboard/test/backtest launcher. |
| README(4).md | Original project setup, usage and limitations documentation; superseded for portfolio purposes by this consolidated README. |
| Phase04-Demo-Walkthrough.pptx | Seven-slide dashboard walkthrough and testing demonstration. |
| Test output.pdf | Recorded unit, integration and system test results. |
| Known bugs.pdf | Four outstanding defects and proposed fixes. |

## Model Evaluation

The cached robustness snapshot dated October 25, 2026 reports historical-mean optimization beating equal-weight in 3 of 6 windows and experimental Ridge beating historical-mean in 2 of 6.

| Model | Information coefficient | Hit rate | Clipped predictions |
|---|---:|---:|---:|
| Historical mean | -0.066 | 52.9% | N/A |
| Ridge | 0.023 | 52.6% | 0% |
| LightGBM | 0.054 | 52.7% | 59% |

Both ML models failed the pre-registered requirement to beat the baseline on both metrics. Historical expected returns remain the default; ML is experimental and is not used for dashboard recommendations or the CLI engine. The robustness figures are historical snapshots, not proof of profitability, and are subject to the policy mismatch below.

## Testing and Validation

The supplied November 17, 2026 test report records **21 passed in 5.44 seconds** (6 integration, 5 system, 10 unit tests). This supersedes the older README's count of 18.

- Dry-run from 100% cash: 37.2% maximum drift, five proposed orders, zero broker submissions and one audit row.
- Fake-broker submission path: five accepted orders, UUID identifiers serialized as text.
- Holdings already at target: no trades.
- Cash scaling: 7% cash and 4.65% minimum whole-portfolio stock allocation.
- Dashboard smoke test, replay controls, database round trip, missing-price rejection and trade sizing checks.

These are recorded offline test results, not independently rerun here. The actual tests directory was not included in the supplied files. Passing tests do not establish production readiness.

## Known Bugs and Limitations

| Priority | Outstanding issue | Proposed remediation |
|---|---|---|
| 1 | Backtest measures drift against the last traded target, whereas the CLI engine compares with a fresh target. Historical results may understate turnover and costs. | Align policies and regenerate backtests and cached robustness results. |
| 2 | A partial broker submission failure can skip the audit write; scheduler error wording can incorrectly imply no orders were sent if submission is enabled. | Capture per-order outcomes, stop on failure and persist the audit record. |
| 3 | Removing a ticker from the universe does not liquidate its old holding, potentially causing repeated drift and excess purchases. | Explicitly handle removed holdings and validate available cash. |
| 4 | The cash-buffer integration test reportedly checks only that output is nonempty. | Assert actual cash weights near the configured target. |

The supplied source still exhibits the first three issues; the fourth is reported in Known bugs.pdf and cannot be independently inspected without the test source. Other limitations include fixed-universe hindsight bias, noisy expected returns, unofficial Yahoo Finance data, simplified fills and transaction costs, and no demonstrated regulatory compliance.

## Setup and Usage

From the directory containing the source files, on macOS or Linux:

```bash
bash run.sh dashboard
# Or install and launch manually:
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
streamlit run dashboard.py
```

Select Offline demo for synthetic data without broker credentials. Yahoo Finance mode requires internet access. Initial dependency installation also requires internet access.

```bash
# Requires the original tests/ directory, not included in these uploads
bash run.sh test --demo
# Historical comparison (requires market data)
bash run.sh backtest
```

The separate CLI dry-run requires network access and Alpaca paper-account credentials because it reads account holdings. Keep secrets in environment variables, never commit them, and keep ALPACA_PAPER=true. The dashboard needs no broker keys. Do not enable real-money execution with the known defects unresolved.

## Technologies

Python, pandas, NumPy, yfinance, PyPortfolioOpt, scikit-learn, optional LightGBM, Streamlit, Plotly, SQLite, alpaca-py, APScheduler and pytest.

## Learning Outcomes

Through Phase 04, our team integrated financial data, optimization, model evaluation, interactive visualization and persistent logging into a single prototype. I learned how system integration, regression testing, safe defaults and transparent documentation help identify the gap between a working demonstration and a reliable deployed system.

## Next Steps

Resolve the four documented bugs, strengthen cash-buffer and failure-path tests, rerun robustness comparisons with consistent policies, improve market data reliability and validate paper-trading behavior before any deployment.

## Disclaimer

Educational prototype only. The dashboard is simulation-only. Historical performance and synthetic demonstrations do not predict future returns. This software is not financial, investment or trading advice.
