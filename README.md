# FinSight: Bank NPA Prediction & Credit Risk Modelling 🏦📉

## 📌 Overview
FinSight is an end-to-end Credit Risk Modelling and Non-Performing Asset (NPA) Prediction project. It aims to identify high-risk loans, analyze the macroeconomic and borrower-specific factors driving defaults, and engineer robust features for downstream machine learning models. 

By integrating borrower financials, CIBIL scores, collateral details, and macroeconomic indicators (such as RBI Repo Rate and CPI), this project provides a holistic view of credit risk.

## 🚀 Project Structure

The project is structured into three main Jupyter Notebooks:

### 1. Data Acquisition, Joining & Cleaning (`FinSight_Q1_Simple.ipynb`)
- **Data Ingestion:** Loads 9 separate tabular CSV files and converts them to highly efficient Parquet format to save memory.
- **Data Integration:** Merges all 9 tables comprehensively using `loan_id` as the primary key.
- **Data Quality & Cleaning:** Identifies 8 key data quality issues (missing values, duplicates, outliers), handles missing data mechanisms (MCAR/MAR/MNAR), and winsorizes highly skewed columns (1st and 99th percentiles) to stabilize predictive models.

### 2. Exploratory Data Analysis (EDA) (`FinSight_Q2_Simple.ipynb`)
Contains **12 extensive visualizations** aimed at uncovering insights related to NPA and defaults:
- Distribution of Loan Status & Default Rates.
- Impact of CIBIL Scores, Loan Grades, and Loan Purposes on Defaults.
- Regional (State-wise) Default Analysis.
- Macroeconomic Impact: RBI Repo Rate overlay vs. Default Rates over time.
- Loss Given Default (LGD) analysis for defaulted loans.

*For detailed findings, please refer to the [Insights Report](Insights_Report.md) included in this repository.*

### 3. Feature Engineering (`FinSight_Q3_Simple.ipynb`)
Engineers **12 business-centric features** grouped into 4 risk categories to train robust predictive models:
1. **Income & Debt Stress:** `loan_to_income_ratio`, `monthly_debt_burden`, `income_stability_ratio`
2. **Credit Utilization & Bureau:** `credit_utilisation_gap`, `delinquency_risk_score`, `credit_history_depth`
3. **Collateral & Loan Risk:** `collateral_coverage_ratio`, `interest_burden_ratio`, `grade_risk_score`
4. **Macroeconomic & Regional:** `branch_npa_rate`, `macro_stress_index` (Repo + CPI), `covid_year_flag`

## 🛠️ Technologies Used
- **Python** (Pandas, NumPy)
- **Data Visualization:** Matplotlib, Seaborn
- **Data Formats:** CSV, Parquet

## 🎯 Goal
This repository serves as a robust data pipeline and analytical foundation for banking institutions to predict loan defaults, optimize their credit portfolios, and mitigate systemic financial risks.
