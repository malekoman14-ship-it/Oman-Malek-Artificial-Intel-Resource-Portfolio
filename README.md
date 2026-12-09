# Oman Malek | Artificial Intelligence Resource Portfolio

## Course Overview

**Course:** ITAI 2277 – Artificial Intelligence Resource Reference  
**Semester:** Fall 2026  
**Institution:** Houston Community College  
**Instructor:** Sitaram Ayyagari  
**Student:** Oman Malek

This portfolio documents my learning throughout ITAI 2277, from project planning and data preparation to machine-learning experimentation, system integration and professional presentation. The course provided practical experience in applying AI, data science and software engineering to a real-world problem through a team-based capstone project.

## Featured Project: Top-5 Mega-Cap Rebalancing Engine

Our team developed an educational portfolio analytics prototype for five US mega-cap stocks: NVDA, AAPL, GOOGL, MSFT and AMZN. The system combines historical market data, portfolio optimization, experimental machine learning, backtesting and an interactive Streamlit dashboard.

**Team:** Andre Ellis, Muhammadayan Syed, Abraham Barreto, Oman Malek and Winston Lee.

## Course Portfolio

| Phase | Focus | Key learning outcomes |
|---|---|---|
| [Phase 01 – Project Definition and Planning](./Phase%2001%20Project%20Definition%20and%20Planning/) | Problem definition, proposal and architecture | Requirements, feasibility, risk management and teamwork |
| [Phase 02 – Data Foundation](./Phase%2002%20Data%20Foundation/) | Data collection, preprocessing and EDA | Data validation, feature engineering, chronological splitting and statistical analysis |
| [Phase 03 – Model Development](./Phase%2003%20Model%20Development/) | Ridge, LightGBM and portfolio backtesting | Model training, hyperparameter tuning, evaluation and evidence-based model selection |
| [Phase 04 – System Integration](./Phase%2004%20System%20Integration/) | Streamlit prototype, SQLite and testing | Modular development, visualization, audit logging, debugging and safe defaults |
| [Phase 05 – Finalization and Presentation](./Phase%2005%20Finalization%20and%20Presentation/) | Final documentation and professional presentation | Communicating technical work, results, limitations and practical applications |

## Project Workflow

```mermaid
flowchart LR
 A[Problem definition] --> B[Data collection and EDA]
 B --> C[Model development]
 C --> D[Evaluation and optimization]
 D --> E[System integration]
 E --> F[Testing and presentation]
```

## Technical Skills and Tools

| Area | Technologies and concepts |
|---|---|
| Programming | Python, modular software design |
| Data science | pandas, NumPy, yfinance, exploratory data analysis |
| Machine learning | scikit-learn, Ridge regression, LightGBM, walk-forward validation |
| Optimization | PyPortfolioOpt, Modern Portfolio Theory, max-Sharpe, Ledoit-Wolf covariance |
| Application development | Streamlit, Plotly, interactive dashboards |
| Integration | SQLite, Alpaca paper-trading adapter, APScheduler |
| Testing and collaboration | pytest, Git, GitHub, technical documentation |

## Key Project Outcomes

- Integrated five dashboard screens for portfolio analysis, backtest replay, model comparison, run history and methodology.
- Implemented a 7% target cash reserve and a 4-percentage-point drift threshold.
- Evaluated Ridge and LightGBM against a historical-mean baseline. Neither passed the predefined validation gate, so ML remained experimental.
- The recorded Phase 04 test report shows 21 passing offline tests in 5.44 seconds.
- Documented four outstanding defects, including a mismatch between backtest and execution policies. Passing tests do not establish production readiness.

## Real-World Applications

The skills developed in this course can be applied to financial analytics, business intelligence, predictive modeling, decision-support systems, automated data pipelines and AI application development. The project demonstrates how to turn analytical requirements into a working prototype while evaluating reliability and communicating limitations.

## Personal Reflection

Throughout this course, I developed a stronger understanding of the complete AI project lifecycle. I learned how data quality affects model performance, how to compare models using measurable criteria, and how to integrate analytical components into an interactive application. An important lesson was that a more complex AI model is not necessarily a better solution. Testing, transparency, teamwork and responsible deployment are essential parts of building useful AI systems.

## Professional Portfolio

This repository showcases my academic project experience and developing skills in artificial intelligence, machine learning, data analytics and Python application development.

**GitHub:** [malekoman14-ship-it](https://github.com/malekoman14-ship-it)

## Disclaimer

This is an academic team project for educational purposes. The dashboard is simulation-only, and the separate execution engine is intended for dry-run and paper trading. Historical results are not predictions of future performance. This project is not financial or investment advice.
