# Phase 02 – Data Foundation

## Top-5 Mega-Cap Rebalancing Engine

**Course:** ITAI 2277 | Fall 2026  
**Professor:** Sitaram Ayyagari  
**Team:** Andre Ellis, Muhammadayan Syed, Abraham Barreto, Oman Malek, Winston Lee

## Overview

During weeks 4–6, our team focused on data acquisition, quality assessment, preprocessing, feature engineering and exploratory data analysis (EDA) for the portfolio rebalancing engine.

## Data Sources

- **yfinance:** adjusted closing prices for NVDA, AAPL, GOOGL, MSFT and AMZN.
- **FRED (DTB3):** three-month Treasury bill yield as the risk-free rate.
- **SPY:** external market benchmark.
- **Alpaca:** proposed independent price reconciliation and paper-trading data source.

The saved notebook reports live yfinance and FRED data covering January 2, 2015 through August 28, 2026 (2,931 price sessions). Synthetic prices and a constant risk-free rate are available as labeled fallbacks.

## Data Pipeline

```mermaid
flowchart LR
 A[Acquire data] --> B[Quality checks] --> C[Preprocess] --> D[Chronological splits] --> E[EDA] --> F[Model development]
```

The report specifies timestamped raw snapshots, SHA-256 hashes, a manifest and processed Parquet files. The notebook calculates daily and weekly log returns, 21-day and 63-day rolling volatility, momentum, drawdown and market beta; rolling correlations are explored separately.

| Split | Period | Return observations |
|---|---|---:|
| Training | 2015–2021 | 1,762 |
| Validation | 2022–2023 | 501 |
| Test | 2024–August 2026 | 667 |

Chronological splitting is intended to prevent future information from leaking into model selection.

## EDA Findings

| Analysis | Saved notebook finding |
|---|---|
| Data quality | Zero duplicate dates and zero missing values across the five aligned price series; one daily move above 25% flagged for review. The weekday-calendar check reports 110 absent weekdays, which may include exchange holidays. |
| Return distributions | Jarque-Bera tests reject normality for all five stocks; fat tails warrant caution. |
| Correlation and PCA | The first principal component explains 68.2% of variance, indicating substantial shared risk. |
| Covariance estimation | Ledoit-Wolf shrinkage reduces the condition number from 28.6 to 24.8 on the 756-day window. |
| Optimizer sensitivity | Rolling-window and bootstrap analyses examine how target weights change with estimation noise. |
| Drift thresholds | Simulations compare 2%, 4% and 6% thresholds, illustrating the trade-off between turnover costs and tracking target weights. |

## Baseline Evaluation Plan

Compare equal-weight rebalanced, equal-weight buy-and-hold, market-cap weighted, minimum-variance, max-Sharpe and SPY buy-and-hold strategies using CAGR, volatility, Sharpe ratio, maximum drawdown, turnover and transaction-cost drag. Final baseline results are not established in the submitted report.

## Technologies

Python, pandas, NumPy, yfinance, pandas-datareader, SciPy, scikit-learn, PyPortfolioOpt, Matplotlib and Seaborn.

## Learning Outcomes

This phase demonstrates how data quality, chronological splitting, statistical analysis and covariance estimation support portfolio model development. It also highlights why diversification cannot be judged by stock count alone and why optimizer outputs must be evaluated for sensitivity and estimation uncertainty.

## Deliverables

- EDA_notebook.ipynb — executable exploratory analysis notebook.
- EDA_notebook.pdf — exported notebook with code, charts and results.
- Phase 02 Assignment - Data Report.docx — data methodology, limitations and evaluation plan.
- Phase 02 Assignment - Data Report Presentationv3-1.pptx — presentation of the data milestone.

## Limitations and Next Steps

The fixed universe introduces hindsight selection bias. yfinance is unofficial and rate-limited. The report identifies unresolved cash-buffer accounting and drift-gating issues in the backtest. Cross-source reconciliation is not demonstrated in the saved notebook. Future work includes CAPM or shrinkage expected-return estimators, dynamic universe selection, a Streamlit dashboard and a more reliable market data feed.

## Disclaimer

Educational project only; paper trading exclusively. Not financial, investment or trading advice. Historical results do not predict future performance.
