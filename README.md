<div align="center">



\# FMCG Trade Promotion ROI \& Gross Margin Optimization Engine

\### End-to-End Econometric Pricing, Star Schema Warehouse \& What-If P\&L Simulator



!\[Python](https://img.shields.io/badge/Python-3.14-3776AB?style=for-the-badge\&logo=python\&logoColor=white)

!\[MySQL](https://img.shields.io/badge/MySQL-8.0\_Star\_Schema-4479A1?style=for-the-badge\&logo=mysql\&logoColor=white)

!\[Power BI](https://img.shields.io/badge/Power\_BI-DAX\_\&\_What--If\_Simulator-F2C811?style=for-the-badge\&logo=powerbi\&logoColor=black)

!\[Excel](https://img.shields.io/badge/Excel-Automated\_DQ\_Audit-217346?style=for-the-badge\&logo=microsoftexcel\&logoColor=white)

!\[Pytest](https://img.shields.io/badge/Pytest-Automated\_Governance-0A9EDC?style=for-the-badge\&logo=pytest\&logoColor=white)



\*Isolating baseline cannibalization, post-promo pantry loading, and margin-dilutive discount mechanics across 210K+ weekly retail POS records.\*



</div>



\---



\## Executive Snapshot (SCQA Consulting Brief)



| Dimension | Consulting Summary |

| :--- | :--- |

| \*\*Client Situation\*\* | An Indian FMCG food \& beverage manufacturer executes \*\*350+ trade promotions\*\* annually across \*\*Modern Trade\*\*, \*\*General Trade\*\*, and \*\*E-Commerce\*\*, spanning \*\*45 SKUs\*\* and \*\*180 retail outlets\*\* (\~210K weekly POS observations). |

| \*\*Core Complication\*\* | Top-line promotional volume grew \*\*\~11% YoY\*\*, yet \*\*net gross margin compressed by 3.4%\*\*. Leadership lacked SKU-level elasticity visibility to distinguish true incremental demand from \*\*baseline buyer subsidization\*\* and \*\*post-promo volume dips\*\*. |

| \*\*Key Question\*\* | \*Which discount mechanics and channel combinations generate true incremental net profit—and how should trade spend be reallocated to stop margin leakage?\* |

| \*\*Strategic Answer\*\* | Built a deterministic pipeline (Python Quarantine ETL → MySQL 8.0 Star Schema → Log-Log OLS Elasticity Engine → Power BI What-If Simulator) revealing that \*\*\[XX.X%] of promotions destroyed net profit (leaking ₹\[XX.XX] Lakhs)\*\*, while shifting Modern Trade spend into \*\*End-Cap Displays + shallow 8%–10% discounts\*\* lifts net margin without eroding unit contribution. |



\---



\## End-to-End Production Architecture



```mermaid

flowchart LR

&#x20;   A\["Raw POS \& Promo Feeds<br/>(210K+ Weekly Rows)"] -->|Webhook Retries,<br/>Returns \& Bad Dates| B\["Python Quarantine ETL<br/>(src/02\_etl\_cleaning.py)"]

&#x20;   B -->|Quarantined Rows| C\["Excel DQ Audit Workbook<br/>(docs/Project1\_Data\_Quality\_Audit.xlsx)"]

&#x20;   B -->|Validated Tables + Pytest| D\["MySQL 8.0 Star Schema<br/>(fact\_weekly\_pos + 3 Dims)"]

&#x20;   D -->|Indexed KPI Views| E\["Log-Log OLS Elasticity Engine<br/>(src/03\_elasticity\_tpo\_model.py)"]

&#x20;   E -->|Scorecards \& Coefficients| F\["2-Page Power BI Simulator<br/>(DAX What-If Margin Engine)"]

