# Oliwier Szymański

**Analytics Engineer · Quantitative & Credit Risk Analytics · Banking & Macro Systems**  
Warsaw, Poland


I design and build end-to-end analytical platforms that transform regulatory, macroeconomic, and market data into tested, production-grade decision systems. My work focuses on banking sector stability, credit-cycle diagnostics, household mortgage stress forecasting, and systematic market regime detection.

---

### Core Capabilities

- **Analytics Engineering & Data Modeling:** Layered warehouse architectures (`raw -> staging -> intermediate -> marts`) using **dbt Core**, **T-SQL**, and **PostgreSQL**, complete with automated data quality tests, source freshness checks, and lineage documentation.
- **Banking & Credit Risk Analytics:** Ingestion and normalization of official Polish supervisory and central-bank datasets (**KNF**, **NBP**, **GUS**) to track capital adequacy, liquidity buffers (`LCR`, `NSFR`), asset quality (`NPL`), and borrower Debt-to-Income (`DTI`) sensitivity.
- **Quantitative & Macroeconomic Modeling:** Point-in-time feature stores using SQL window functions, rule-based and unsupervised regime classification (`Gaussian Mixture Models`), and leakage-free time-series cross-validation (`TimeSeriesSplit`).
- **Production Pipelines & Decision Interfaces:** Idempotent Python ETL engines backed by containerized **SQL Server** instances and interactive **Streamlit** / **Plotly** executive dashboards.

---

### Selected Systems & Architecture

#### [Polish Banking Sector Resilience & Credit Cycle Monitor](https://github.com/oliszymanski/Polish-Banking-Sector-Resilience-Credit-Cycle-Monitor)
`Python` · `dbt Core` · `SQL Server` · `T-SQL` · `Streamlit` · `Plotly` · `Docker`

Production-style analytics engineering platform transforming monthly Polish Financial Supervision Authority (KNF), National Bank of Poland (NBP), and macroeconomic feeds into tested executive marts.
- **Layered dbt Architecture:** Structures supervisory balance-sheet, liquidity, capital, and loan series across `staging`, `intermediate`, and `marts` layers with automated schema tests (`unique`, `not_null`, referential integrity, and domain range checks) and `dbt docs` lineage.
- **Executive Risk Scorecards:** Delivers credit-cycle positioning, banking resilience metrics (`TCR`, `LCR`, `NSFR`, `NPL`, `ROE`), and household borrower stress signals through a read-only mart layer consumed by Streamlit.

#### [Polish Macro Regime Detector & Mortgage Stress Forecaster](https://github.com/oliszymanski/Polish-Macro-Regime-Detector-and-Mortgage-Stress-Forecaster)
`Python` · `SQL Server 2025` · `T-SQL` · `scikit-learn` · `Streamlit` · `Plotly` · `Docker`

End-to-end macroeconomic data pipeline, SQL Server feature store, and 3-month forward borrower repayment stress model built on 10 years of Polish monetary, inflation, FX, and real-economy data.
- **Declarative T-SQL Feature Store:** Automates NBP and Finwire/GUS API ingestion with unit validation, computing rolling 36-month Z-scores (with zero-variance guards) and 3-month deltas inside atomic `XACT_ABORT` stored procedures.
- **Calibrated Forecasting & DTI Simulator:** Combines rule-based and 3-state GMM regime labels with chronological 5-fold `TimeSeriesSplit` stress forecasting (`0.9937` OOF ROC-AUC, `0.0342` Brier score) and an interactive PLN fixed-annuity DTI shock simulator.

#### [Quantitative Market & Sector Rotation Analytics Pipeline](https://github.com/oliszymanski/sector-regime-pipeline)
`Python` · `SQL Server` · `T-SQL` · `SQLAlchemy` · `Streamlit` · `Plotly` · `Docker`

Quantitative equity pipeline classifying US market volatility and trend regimes across 10 years of S&P 500 sector ETF data (`SPY` and 9 sector benchmarks).
- **In-Database Window Analytics:** Offloads 200-day moving averages, 20-day annualized realized volatility, and daily cross-sectional sector ranks (`DENSE_RANK`, `LAG`, `STDEV`) into indexed T-SQL views.
- **Tactical Allocation Dashboard:** Classifies four macro-market quadrants (`Bull_LowVol`, `Bull_HighVol`, `Bear_LowVol`, `Bear_HighVol`) and computes historical regime-conditioned sector tilts.

#### Supporting Quantitative & Credit Utilities
- **[Loan Risk Prediction](https://github.com/oliszymanski/loan-risk-prediction):** Supervised machine-learning pipeline evaluating borrower default probability, feature importance, and classification trade-offs for retail credit underwriting.
- **[Finance Math](https://github.com/oliszymanski/finance-math):** Modular Python library implementing core financial mathematics, time-value-of-money calculations, annuity schedules, and risk-return utilities.

---

### Technical Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server_&_T--SQL-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![dbt Core](https://img.shields.io/badge/dbt_Core-FF694B?style=flat-square&logo=dbt&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

*Open to collaborations and roles in Analytics Engineering, Financial Data Analytics, and Quantitative Risk.*
