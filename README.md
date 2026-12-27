# Thuc Cao

**Data Science Associate** at **3Kalo Texas Corp** (Garland, TX) · B.S. in Data Science, Minors in Economics & Statistics, **Rutgers University** (May 2026)

I build econometric, forecasting, and quantitative risk systems in **Python, SQL, and R**—grounded in strict data reconciliation, automated testing, and honest out-of-sample evaluation.

**[Portfolio Website](https://sites.google.com/view/thuccao)** · **[Resume (PDF)](https://duythuccao.github.io/ThucCao_Resume.pdf)** · **[LinkedIn](https://www.linkedin.com/in/thucduycao/)** · **[duythuccao@outlook.com](mailto:duythuccao@outlook.com)**

---

## Flagship Project

### [Payment Reconciliation & Receivables Risk Engine](https://github.com/DuyThucCao/receivables-recon-risk-engine)
*PostgreSQL · Python · SQL · Streamlit · 183 Automated Tests* · **[CFO Report (PDF)](https://github.com/DuyThucCao/receivables-recon-risk-engine/blob/main/reports/cfo_report.pdf)** · **[Technical Dossier (PDF)](https://github.com/DuyThucCao/receivables-recon-risk-engine/blob/main/docs/project_dossier/project_dossier.pdf)**

- Three-way payment reconciliation (claims, remittances, bank deposits) across **163,218 simulated records**, passing all **24 control totals** to the cent (`$0.00` max diff) and closing all **820 days**.
- 13-week cash flow forecast built on an absorbing **Markov chain**, survival analysis, and **Monte Carlo** simulation: **79.1%** and **96.1%** empirical coverage at the 80% and 95% intervals across **741 simulated forecast-weeks**.
- Answers seven quantitative decision questions across corporate finance, treasury, actuarial reserving, credit borrowing base, pharmacy FIFO margins, and payer contract economics (top simulated payer underpayment **1.61%**, 95% CI `1.15%–2.15%`).

---

## Selected Quantitative & Empirical Projects

| Project | Reported research result | Stack & Deliverables |
|---|---|---|
| **[Market Volatility Risk Assessment](https://github.com/DuyThucCao/market-volatility-risk-assessment)** | Student-t GARCH(1,1) daily 95% VaR recorded **27 breaches in 501 out-of-sample days** (`5.4%`, Kupiec `p = 0.69`); average absolute move **1.47%** on FOMC rate-change days vs. **0.76%** on non-event days (`p = 0.013`). | Python, `arch`, Streamlit, 5 unit tests |
| **[U.S. GDP Growth Forecasting](https://github.com/DuyThucCao/gdp-growth-forecasting)** | Benchmarked 6 models on **24 FRED series** (expanding window from 2015; revised FRED data, so pseudo out-of-sample): Ridge cut 4-quarter MSFE by **53%** vs. random walk while matching a naive historical mean benchmark. | Python, `statsmodels`, `scikit-learn` · [Research Paper](https://github.com/DuyThucCao/gdp-growth-forecasting/blob/main/reports/Final%20Project%20Econ%20424.pdf) |
| **[NBA Win Probability vs. Betting Markets](https://github.com/DuyThucCao/nba-win-probability-markets)** | Reconciled **19,822 games** against Basketball-Reference (24 errors fixed); closing market beat walk-forward Elo + logistic model (Brier **0.2055** vs. **0.2141** on 13,486 out-of-sample games), with no incremental information detected beyond closing odds in this sample. | Python, Elo, Logistic Regression, 11 unit tests |
| **[Risk-Aware Portfolio Optimizer](https://github.com/DuyThucCao/risk-aware-portfolio-optimizer)** | Walk-forward test on 8 ETFs (2019–2025): CVaR, turnover, and vol-target constraints cut annual turnover from **306% to 27%** and lowered volatility (`13.1%`) and max drawdown (`-22.8%`), while equal weight kept the highest Sharpe (`0.72` vs. `0.69`). | Python, `CVXPY`, Streamlit, 66 unit tests · [Report](https://github.com/DuyThucCao/risk-aware-portfolio-optimizer/blob/main/reports/project_report.md) |
| **[Healthcare Utilization & Billing Analysis](https://github.com/DuyThucCao/healthcare-data-analysis)** | Audited **55,392 cleaned synthetic encounters** (`55,500` raw), uncovering **5,488 repeated admissions** causing CV leakage (RF AUC dropped from `0.60` to `0.50`) and verifying null billing variance (`R² = 0.0003`). | R, `tidyverse`, `tidymodels` · [Interactive Report](https://duythuccao.github.io/healthcare-data-analysis/report.html) |
| **[Student Academic Performance](https://github.com/DuyThucCao/student-performance-analysis)** | Exploratory analysis of 1,000 student records across four majors showing test scores track GPA only in Economics (`rho = 0.37`, `p < 0.001`). | R, `plotly`, R Markdown · [Interactive Report](https://duythuccao.github.io/student-performance-analysis/) |

---

## Core Methods & Stack

- **Languages & Data:** Python (`pandas`, `NumPy`, `statsmodels`, `scikit-learn`, `arch`, `CVXPY`), SQL (`PostgreSQL`, `SQL Server`), R (`tidyverse`, `tidymodels`), Git
- **Econometrics & Risk:** Time Series Forecasting, GARCH, Value-at-Risk, PCA Diffusion Models, Absorbing Markov Chains, Survival Analysis, Monte Carlo, Bootstrap, Hypothesis Testing
- **BI & Reporting:** Power BI, Tableau, Streamlit, Plotly, ggplot2, Matplotlib, Advanced Excel, Stata, SAS

**Focus areas:** Quantitative Risk & Markets · Economic & Policy Research · Forecasting & Operations Analytics · Bilingual (English, Vietnamese)
