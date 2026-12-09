# Phase 01 – Project Definition and Planning

## Top-5 Mega-Cap Rebalancing Engine

**Course:** ITAI 2277 – Artificial Intel Resource Ref, Fall 2026

**Professor:** Sitaram Ayyagari

**Team:** 2

## Project Overview

Our team proposed a Python-based portfolio allocation and rebalancing engine for NVDA, AAPL, GOOGL, MSFT and AMZN. The system uses Modern Portfolio Theory and mean-variance optimization to calculate target weights rather than attempting high-frequency trading.

## Objectives and Risk Controls

- Long-only maximum Sharpe ratio optimization, with minimum volatility as an alternative.
- Maximum individual stock allocation of 40%.
- Weekly monitoring and rebalancing when drift exceeds 4 percentage points.
- Maintain a 7% cash buffer and consider transaction costs and minimum trade sizes.
- Default to dry-run and paper trading.

## Proposed Workflow

```mermaid
flowchart LR
 A[Fetch Prices] --> B[Optimize] --> C[Check Drift] --> D[Paper Trading]
```

| Stage | Technology | Purpose |
|---|---|---|
| Fetch prices | yfinance | Collect and validate three years of historical prices |
| Optimize | PyPortfolioOpt | Calculate target weights using Ledoit-Wolf shrinkage |
| Check drift | pandas, NumPy | Compare actual and target weights |
| Execute | Alpaca | Simulate cost-aware orders |
| Schedule and audit | APScheduler, SQLite | Automate checks and record results |

## My Learning – Oman Malek

I learned how financial data collection, mathematical optimization, portfolio monitoring and automated execution can work together as a complete system. I also learned the importance of risk controls, data validation and simulated testing before using real money.

## Deliverables

- Project Proposal-1.pdf – Project objectives and technical architecture.
- Project Slideshow-1.pdf – Design decisions, workflow and safeguards.
- Team - 2 Journal Of Phase - 1.pdf – Team learning and reflections.

## Future Improvements

Dynamic stock selection, Streamlit dashboard, reliable market data feeds, and Telegram or Discord alerts.

## Phase Status

This phase establishes the project proposal and design; implementation and testing belong to subsequent phases.

## Disclaimer

Educational use and paper trading only. Not financial, investment or trading advice. Past optimization results do not guarantee future performance.
