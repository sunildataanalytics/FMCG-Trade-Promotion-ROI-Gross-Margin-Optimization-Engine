\# FMCG Trade Promotion ROI \& Gross Margin Optimization Engine



!\[Python](https://img.shields.io/badge/Python-3.14-3776AB?logo=python\&logoColor=white)

!\[MySQL](https://img.shields.io/badge/MySQL-8.0\_Star\_Schema-4479A1?logo=mysql\&logoColor=white)

!\[PowerBI](https://img.shields.io/badge/Power\_BI-DAX\_\&\_What--If\_Simulator-F2C811?logo=powerbi\&logoColor=black)

!\[Tests](https://img.shields.io/badge/Pytest-5%2F5\_Data\_Quality\_Checks-16A34A)



\---



\## 1. Executive Brief (Client Situation \& Complication)



\* \*\*Business Context:\*\* An Indian FMCG food \& beverage manufacturer executes 350+ trade promotions across \*\*Modern Trade\*\*, \*\*General Trade\*\*, and \*\*E-Commerce\*\* channels covering 45 SKUs and 180 retail outlets (\~210K weekly POS records).

\* \*\*The Complication:\*\* Top-line promotional volume rose \~11% year-over-year, yet \*\*net gross margin eroded by 3.4%\*\*. Category managers lacked visibility into how much promotional lift came from true incremental buyers versus \*\*baseline cannibalization\*\* (subsidizing loyal repeat buyers) and \*\*post-promo pantry loading\*\*.

\* \*\*Objective:\*\* Build an end-to-end decision engine—from dirty POS quarantine and MySQL 8.0 Star Schema modeling to SKU-level log-log price elasticity estimation and an interactive Power BI What-If simulator—to eliminate margin-dilutive promotions and reallocate trade spend.



\---



\## 2. End-to-End Architecture



```text

\[Raw Enterprise POS \& Promo Logs: 210K+ Rows]

&#x20;       │  (Duplicate webhook retries, negative returns, corrupted NULL strings, future dates)

&#x20;       ▼

\[Python ETL \& Quarantine Gate (src/02\_etl\_cleaning.py) + Pytest Suite]

&#x20;       │  (Deduplication, anomaly quarantine, multi-tab .xlsx Audit Report)

&#x20;       ▼

\[MySQL 8.0 Star Schema Warehouse (sql/01\_schema\_and\_views.sql)]

&#x20;       │  (fact\_weekly\_pos, dim\_sku, dim\_store, dim\_promotion + indexed KPI views)

&#x20;       ▼

\[Econometric Elasticity \& ROI Engine (src/03\_elasticity\_tpo\_model.py)]

&#x20;       │  (Log-log OLS price elasticity per SKU + incremental profit scorecard)

&#x20;       ▼

\[2-Page Power BI Executive P\&L Command Center \& Discount Simulator]

