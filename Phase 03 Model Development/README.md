# Phase 03 – Model Development

## Top-5 Mega-Cap Rebalancing Engine

**Course:** ITAI 2277 – AI Capstone | Fall 2026  
**Professor:** Sitaram Ayyagari  
**Team:** Andre Ellis, Muhammadayan Syed, Abraham Barreto, Oman Malek, Winston Lee  
**Timeline:** Weeks 7–10

## Overview

Phase 03 builds on the data foundation by developing, training, tuning and evaluating a working machine-learning return forecaster for NVDA, AAPL, GOOGL, MSFT and AMZN. The goal is to determine whether learned return estimates improve portfolio allocation compared with historical mean returns, after accounting for risk and trading costs.

## System Architecture

```mermaid
flowchart TD
 A[Market data: yfinance, FRED, SPY] --> B[Validation and preprocessing]
 B --> C[Feature engineering]
 B --> D[Historical mean returns]
 C --> E[Ridge and LightGBM forecasts]
 D --> F[Max-Sharpe optimizer]
 E -. Experimental path disabled by default .-> F
 F --> G[Target weights and drift checks]
 G --> H[Alpaca paper-trading dry run]
 F --> I[Backtesting and evaluation]
```

The optimizer uses Ledoit-Wolf covariance shrinkage, a 756-day lookback, 5–40% stock weight bounds, a 7% cash reserve and a 4-percentage-point drift threshold.

## Model Architecture and Training

- Ridge regression: primary candidate, regularized linear regression.
- LightGBM: comparison model, gradient-boosted decision trees.
- Pooled model across five stocks with ticker identity as an input.
- Features: 21/63-day volatility, 12-month momentum, drawdown and beta relative to SPY.
- Target: next five trading days' return; the presentation also compares a 21-day horizon.
- Expanding-window walk-forward training, refitting every 21 trading days using past data only.

| Dataset | Period | Observations (trading days) |
|---|---|---:|
| Training | 2015–2021 | 1,762 |
| Validation | 2022–2023 | 501 |
| Test | 2024–August 2026 | 667 |

## Hyperparameter Tuning and Validation

The saved notebook reports the following original validation gate:

| Model | Information coefficient | Directional hit rate |
|---|---:|---:|
| Historical mean | -0.0657 | 52.89% |
| Ridge | 0.0232 | 52.57% |
| LightGBM | 0.0542 | 52.69% |

Both ML models improve rank correlation but fail to beat the baseline on directional accuracy. The notebook's subsequent tuning selects Ridge alpha = 0.1 and LightGBM depth = 4, 200 estimators; neither clears the original gate. The presentation reports a separate 16-configuration horizon and parameter comparison, selecting five-day Ridge alpha = 0.1 under a clipping-rate limit. LightGBM frequently produces extreme forecasts.

## Portfolio Backtesting

The Phase 03 presentation reports these held-out test results (January 2024–August 2026), with 5 basis points per trade and a 7% cash reserve:

| Strategy | CAGR | Sharpe | Maximum drawdown |
|---|---:|---:|---:|
| Max-Sharpe historical mean | 44.3% | 1.34 | -28.1% |
| Max-Sharpe 50/50 ensemble | 41.2% | 1.31 | -27.4% |
| Equal-weight rebalanced | 34.8% | 1.26 | -25.4% |
| Equal-weight buy and hold | 37.2% | 1.19 | -27.4% |
| Max-Sharpe ML forecast | 31.5% | 1.18 | -25.3% |
| SPY buy and hold | 21.6% | 1.05 | -18.8% |
| Minimum variance | 24.5% | 0.98 | -25.0% |

The historical-mean engine grew a simulated $1 to $2.65. The ML forecast improved test IC (0.060 versus -0.022) but increased annual turnover from 149% to 349%. Bootstrap Sharpe intervals overlap; superiority is not established. The historical engine beat equal-weight in 62% of 1,000 block-bootstrap resamples. The design document separately reports ML outperforming historical estimates in only two of six robustness windows.

## Error Analysis and Interpretability

- The presentation's test-period IC is strongest for NVDA and AMZN and negative for AAPL; the notebook's validation-period ticker analysis shows a different pattern.
- Beta to SPY is a major driver of both models; volatility, momentum and drawdown also contribute.
- Large forecast errors occur around unexpected earnings and policy events.
- The presentation reports that 74% of historical-engine stock-months reach either the 5% floor or 40% cap.
- Phase 02 EDA is retained: PC1 explains 68.2% of variance and shrinkage improves the covariance condition number from 28.6 to 24.8.

## Refinements and Final Decision

Fixed cash-reserve accounting and drift-gating bugs, added the 5% diversification floor, and integrated the forecaster through the optimizer's mu_override hook. Keep USE_ML_FORECASTER = False: improved prediction metrics did not translate into reliable portfolio improvements. Execution remains simulated.

The design document describes experiment tracking as informal and an ensemble as untried; the presentation reports experiment logging and a 50/50 ensemble result. These are retained as distinct source-reported development stages; the uploaded notebook does not independently reproduce the presentation's full test backtest.

## Technologies

Python, pandas, NumPy, scikit-learn, LightGBM, PyPortfolioOpt, SciPy, Matplotlib, Seaborn, yfinance, FRED, Alpaca and SQLite.

## Learning Outcomes

This phase demonstrates model selection, time-series validation, hyperparameter tuning, performance evaluation, error analysis, interpretability and evidence-based deployment decisions. The central lesson is that better forecasts do not necessarily create better portfolios.

## Deliverables

- eda_v7-1.ipynb — exploratory analysis, validation, tuning and interpretability notebook.
- Design_Document_v2.2c-1.pdf — architecture, components, robustness and design decisions.
- Phase_03_Presentation_12_Slides-1.pdf — model development and reported test results.
- Current folder

## Limitations and Next Steps

Fixed-universe hindsight bias, noisy return estimates, sensitivity to market events and limited evidence of outperformance remain. Phase 04 plans include dashboard integration, per-ticker forecasting, dynamic top-five selection and scheduled paper trading.

## Disclaimer

Educational project only. All execution is simulated or paper trading. Historical results do not predict future performance.
