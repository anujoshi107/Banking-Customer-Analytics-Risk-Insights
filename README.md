# 🏦 Banking Customer Analytics & Risk Insights

> End-to-end data analytics project covering SQL-based data ingestion, pandas data cleaning and preprocessing, exploratory data analysis with business insights, and a multi-page Power BI dashboard — built to transform raw banking customer data into actionable strategies for profit maximisation and risk management.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL%20Server-Data%20Ingestion-orange?logo=microsoftsqlserver&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow?logo=powerbi&logoColor=black)
![pandas](https://img.shields.io/badge/pandas-EDA-purple?logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Dataset](#-dataset)
- [Data Ingestion & Cleaning](#-data-ingestion--cleaning)
- [Key Business Insights (EDA)](#-key-business-insights-eda)
- [Power BI Dashboard](#-power-bi-dashboard)
- [Business Impact](#-business-impact)
- [Tech Stack](#-tech-stack)
- [Author](#-author)

---

## 🎯 Project Overview

Banks operate on a razor-thin line between risk and revenue — understanding who their customers are, what they hold, and how they behave is the foundation of every profitable decision. This project builds a **full-lifecycle analytics pipeline** for a banking customer dataset: ingesting and cleaning raw data from SQL Server, performing rigorous exploratory analysis with Python, uncovering the key financial and demographic drivers behind deposits, loans, and balances, and finally delivering a polished **multi-page Power BI dashboard** that puts those insights directly in front of stakeholders.

The guiding principle: **every analysis step connects back to a concrete business lever** — whether that's identifying which customer segments carry the most deposit value, understanding how income shapes borrowing behaviour, or flagging which occupation and nationality clusters represent the highest risk-adjusted opportunity.

---

## 🗂 Dataset

| Attribute | Detail |
|---|---|
| Records | 3,000 customers |
| Columns | 25 features |
| Source | SQL Server (`BankingDB`) |
| Granularity | One row per customer |
| Connection | VS Code Jupyter Notebook via `pyodbc` |

**Key features include:**

| Column | Description |
|---|---|
| `Client_ID` | Unique customer identifier |
| `Age` | Customer age |
| `Nationality` | American, European, African, Asian, Australian |
| `Occupation` | Job title / role |
| `Fee_Structure` | Low / Mid / High fee tier |
| `Loyalty_Classification` | Silver / Gold / Platinum / Jade |
| `Estimated_Income` | Gross estimated annual income |
| `Bank_Loans` | Total bank loan balance |
| `Bank_Deposits` | Total bank deposit balance |
| `Checking_Accounts` | Checking account balance |
| `Saving_Accounts` | Savings account balance |
| `Foreign_Currency_Account` | Foreign currency holding |
| `Business_Lending` | Business lending balance |
| `Credit_Card_Balance` | Outstanding credit card balance |
| `Properties_Owned` | Number of properties owned |
| `Risk_Weighting` | Internal risk score (1–5) |

---

## 🧹 Data Ingestion & Cleaning

Raw data was loaded directly from **SQL Server** into a Jupyter Notebook using `pyodbc` and processed with **pandas**:

- Connected to `BankingDB` via ODBC Driver 18 for SQL Server (trusted connection)
- Loaded the full `Customers` table (3,000 rows × 25 columns) using `pd.read_sql`
- Confirmed **zero null values** across all 25 columns — no imputation required
- Confirmed **zero fully-duplicated rows**, preserving all 3,000 unique records
- Detected **60 duplicate `Client_ID` entries** (customers appearing in multiple rows for multi-product relationships) — handled contextually rather than dropped
- Applied **type normalisation**: converted `Joined_Bank` to proper datetime, validated numeric columns
- Engineered a new **`Income_Band` feature** from `Estimated_Income`:
  - `Low` — income < 100,000
  - `Med` — income 100,000–300,000
  - `High` — income > 300,000

This pipeline produced a clean, fully-typed dataset ready for EDA and Power BI modelling.

---

## 📊 Key Business Insights (EDA)

Exploratory analysis was conducted across three layers — univariate distribution profiling, bivariate cross-segment comparisons, and a correlation heatmap — surfacing the following actionable findings:

---

### 1. Income Band Distribution — The Middle Segment Dominates ⭐⭐⭐⭐⭐

The majority of the customer base falls in the **Medium income band** (income 100K–300K), followed by High earners, with a smaller Low-income segment. This tells the bank that **the bulk of its deposit and lending opportunity sits in the mid-tier**, and product design — from fees to credit limits — should be optimised for this group first, not for outlier high-net-worth clients.

---

### 2. Banking Relationship & Gender Distribution ⭐⭐⭐⭐

- **Banking Relationship (BR):** The customer base skews toward Retail and Private Banking, with smaller Commercial and Institutional pools. Private Bank clients, while fewer, are disproportionately high-value.
- **Gender:** The split is roughly balanced (≈50/50 Male/Female), ruling out gender as a primary segmentation driver for financial products.

---

### 3. Nationality Composition ⭐⭐⭐⭐

**American customers form the largest segment**, followed by European, African, Asian, and Australian. Importantly, when broken down by BR type, **European clients over-index in Institutional and Commercial banking**, while Americans dominate Retail — a meaningful targeting signal for product localisation and advisor assignment.

---

### 4. Loyalty Classification ⭐⭐⭐⭐

Customers are distributed across four loyalty tiers — **Jade, Gold, Silver, and Platinum** — with Jade being the most common. Platinum clients, though fewest, represent the bank's most engaged, highest-lifetime-value relationships and should anchor retention and upsell programmes.

---

### 5. Risk Weighting ⭐⭐⭐⭐

The internal risk score (1–5) reveals a broad distribution across the customer base. Most customers cluster in the **moderate-risk range (2–3)**, with a meaningful tail in the high-risk zone. Cross-referencing risk weighting with loan balances and income bands surfaces which segments are over-leveraged relative to their income — the starting point for credit risk intervention.

---

### 6. Properties Owned — A Proxy for Wealth ⭐⭐⭐

Most customers own **1–2 properties**, with a smaller group owning 3+. Property ownership correlates positively with bank deposits and inversely with credit card reliance — suggesting that property-rich customers make better deposit product targets, while property-poor customers are more credit-dependent.

---

### 7. Deposits & Loans by Income Band ⭐⭐⭐⭐⭐

**High-income customers hold significantly larger bank deposits and business lending balances**, but the **Medium income band collectively represents the largest total deposit pool** due to sheer volume. This dual insight suggests:
- **Premium services** (wealth management, private banking) should target High earners
- **Mass-market deposit and savings products** should be optimised for Medium-income customers

---

### 8. Deposit Concentration by Nationality ⭐⭐⭐⭐

European and American customers account for the **largest share of total bank deposits**, with Asian and African customers holding comparatively smaller balances. This has direct implications for **currency product design and FX offering placement** by nationality segment.

---

### 9. Occupation — Certain Roles Carry Disproportionate Value ⭐⭐⭐⭐

Office Administrators, Accountants, and Database/IT professionals cluster as the most common occupations. However, **deposit and loan balances vary significantly by occupation**, with senior professional roles consistently holding larger balances — suggesting **occupation-based pre-approval thresholds** for credit products would improve targeting efficiency.

---

### 10. Loan-to-Deposit Ratio — A System-Level Risk Signal ⭐⭐⭐⭐⭐

The portfolio-level **Loan-to-Deposit (LDR) ratio is 1.16**, meaning the bank is lending slightly more than it holds in deposits. An LDR above 1.0 signals **elevated liquidity risk** at the portfolio level. This is the most urgent strategic finding: the bank should either grow its deposit base (through savings and deposit product campaigns) or moderate loan origination in higher-risk segments to restore balance.

---

### Summary Table

| Business Parameter | Influence / Insight |
|---|---|
| Income Band | ⭐⭐⭐⭐⭐ Largest profit driver — Medium band dominates volume |
| Loan-to-Deposit Ratio | ⭐⭐⭐⭐⭐ System-level liquidity risk at 1.16 |
| Nationality × Deposits | ⭐⭐⭐⭐ European & American customers concentrate deposit value |
| Banking Relationship Type | ⭐⭐⭐⭐ Private Bank clients are highest-value per customer |
| Occupation | ⭐⭐⭐⭐ Senior professionals carry larger balances |
| Risk Weighting | ⭐⭐⭐⭐ Moderate-risk majority with actionable high-risk tail |
| Loyalty Tier | ⭐⭐⭐⭐ Platinum tier = highest retention priority |
| Properties Owned | ⭐⭐⭐ Wealth proxy — correlates with deposit product fit |
| Gender | ⭐ Balanced split — not a primary segmentation lever |

---

## 📊 Power BI Dashboard

The cleaned dataset was modelled and visualised in a **four-page Power BI dashboard**, giving stakeholders a complete picture from high-level KPIs down to segment-level drilling.

All pages feature interactive slicers for **Banking Relationship**, **Gender**, **Institution Advisor**, and **Joining Year**, enabling stakeholders to filter the entire view dynamically.

---

### Page 1 — Home (Navigation & Quick KPIs)

<p align="center">
  <img src="images/dashboard.png" alt="Banking Dashboard Home" width="800"/>
</p>

The landing page provides top-line KPIs with navigation buttons to all analytical sections:

- **3,000 Total Clients**
- **4.38bn Total Loan** portfolio
- **3.77bn Total Deposits**
- **Loan-to-Deposit Ratio: 1.16**
- **Total Credit Card Amount: 4K**
- **698.73M Saving Account Amount**

Interactive slicers for **Joining Year** and **Gender** let stakeholders immediately filter the view to cohort-level numbers.

---

### Page 2 — Loan Analysis

<p align="center">
  <img src="images/loan.png" alt="Loan Analysis Dashboard" width="800"/>
</p>

A full breakdown of the bank's loan book:

- **4.38bn Total Loan | 1.77bn Bank Loan | 2.60bn Business Lending | 9.53M CC Balance**
- **Bank Loan by BR:** Private Bank clients carry the largest per-head loan balance; Retail and Commercial follow
- **Bank Loan by Nationality:** Europeans and Americans dominate total loan volume
- **Bank Loan by Income Band (donut):** The Medium band accounts for 53% of total loans — risk concentration in the middle tier
- **Bank Loan by Occupation (pie):** Accountants and Office Administrators represent the largest occupational loan clusters (~40% combined)

---

### Page 3 — Deposit Analysis

<p align="center">
  <img src="images/deposit.png" alt="Deposit Analysis Dashboard" width="800"/>
</p>

A full breakdown of deposit composition:

- **160.66M Total Deposit (filtered view) | 87.61M Bank Deposit | 30.82M Saving Account | 398.64K Checking Account**
- **Bank Deposit by BR:** Private Bank dominates per-client deposits; Institutional is comparatively low
- **Bank Deposit by Nationality:** Europeans account for the largest share; African customers the smallest
- **Bank Deposit by Income Band (donut):** High-income clients hold 56.58% of deposits — the affluent segment is the deposit engine
- **Bank Deposit by Occupation (pie):** Office Administrators lead deposit concentration (37.22%), followed by Accountants and Database professionals

---

### Page 4 — Summary (Full KPI Overview)

<p align="center">
  <img src="images/summary.png" alt="Banking Summary Dashboard" width="800"/>
</p>

A consolidated, fully-interactive KPI board with every key metric in one view:

- **Total Clients: 3.00K**
- **Total Loan: 4.38bn | Bank Loan: 1.77bn | Business Lending: 2.60bn**
- **Total Deposit: 3.77bn | Bank Deposit: 2.01bn**
- **Loan-to-Deposit Ratio: 1.16**
- **Checking Account Amount: 963.28M**
- **Total CC Amount: 9.53M | Saving Account Amount: 698.73M**
- **Foreign Currency Amount: 89.65M**
- **Average Client Tenure: 15.96 years**

Slicers for **Banking Relationship**, **Gender**, and **Institution Advisor** allow on-the-fly segmentation of every metric.

---

## 💼 Business Impact

- **Profit maximisation:** Identified the Medium income band as the highest-volume opportunity and the High income band as the highest-margin opportunity — enabling distinct product strategies for each
- **Liquidity risk flag:** LDR of 1.16 is a clear signal that deposit growth initiatives should be prioritised before further loan origination
- **Targeted retention:** Platinum-tier and Private Banking clients are the highest-lifetime-value customers — they should receive dedicated advisor relationships and retention programmes
- **Credit risk segmentation:** Risk-weighting analysis cross-referenced with income and loan data identifies over-leveraged customer clusters, enabling pre-emptive credit limit reviews
- **Segment-specific product design:** Occupation- and nationality-level deposit patterns provide a data-backed foundation for targeted savings and investment product campaigns
- **Decision-ready reporting:** The Power BI dashboard puts all of this directly in front of business stakeholders — no data team required to answer ad-hoc questions

---

## 🛠 Tech Stack

- **SQL Server** — data storage and ingestion
- **pyodbc** — Python-to-SQL Server connection
- **Python** (pandas, matplotlib, seaborn) — data cleaning, feature engineering, EDA
- **Power BI** — multi-page interactive dashboard and stakeholder reporting

---

## 👤 Author

**Anuj**  
Electronics and Communication Engineering | Data Analytics & Software Development

*Feel free to connect for feedback, collaboration, or questions about the methodology.*

---

<p align="center"><i>⭐ If you found this project useful, consider giving it a star!</i></p>
