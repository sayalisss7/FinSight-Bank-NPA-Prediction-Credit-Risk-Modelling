# FinSight: Credit Risk Insights Report 📊

This report outlines the key findings derived from the Exploratory Data Analysis (EDA) of the FinSight Credit Risk Model. The analysis explores macroeconomic variables, borrower demographics, and credit bureau data to uncover the primary drivers behind Non-Performing Assets (NPAs).

## 1. Demographic & Borrower Profile Risk 🧑‍💼
- **Income to Debt Ratio:** Borrowers with a high `loan_to_income_ratio` (where the loan size is disproportionately large compared to their annual income) show a markedly higher probability of default.
- **Monthly Debt Burden:** A higher `monthly_debt_burden` is one of the strongest indicators of cash-flow stress, consistently correlating with late payments.
- **Employment Stability:** `income_stability_ratio` analysis reveals that a longer employment history acts as a strong mitigant against default risk.

## 2. Bureau Data & Credit Utilization 💳
- **Credit CIBIL Scores:** As expected, lower CIBIL scores have a near-linear relationship with higher default rates (Chart 2 KDE). 
- **Credit Utilization Gap:** Borrowers who max out their revolving credit (`credit_utilisation_gap`) before taking a new installment loan are significantly more likely to default.
- **Delinquency History:** The `delinquency_risk_score` (a weighted sum of past delinquencies and public records) is a strong leading indicator. Borrowers with recent public derogatory records carry the highest risk profile.

## 3. Loan Features & Collateral Risk 🏦
- **Loan Grades & Subgrades:** Default rates scale predictably with assigned loan grades (A to G). Grade A loans show minimal risk, while Grade G loans (and their subgrades) exhibit exponential increases in default likelihood (Chart 6).
- **Loan Purpose:** The purpose of the loan significantly alters risk. Certain high-risk categories (like small businesses or debt consolidation) may carry structurally higher default rates (Chart 7).
- **Collateral Coverage:** A higher `collateral_coverage_ratio` not only minimizes the probability of default but also significantly reduces the Loss Given Default (LGD). Loans without adequate security result in near-total losses if defaulted (Chart 11).

## 4. Macroeconomic & Geographic Factors 🌍
- **Regional Stress (State/Branch level):** Default rates vary notably across different states and branches. Features like `branch_npa_rate` highlight localized economic distress or differing origination standards (Chart 8).
- **Macro Stress Index (Repo Rate + CPI):** Overlaying the RBI Repo Rate against default rates reveals that during periods of high-interest rates (high Repo) and inflation (high CPI), floating-rate borrowers face severe repayment pressure, triggering a wave of defaults (Chart 10).
- **The COVID-19 Shock:** The `covid_year_flag` highlights 2020 as an anomaly year, representing a structural break in the time series where defaults spiked purely due to exogenous pandemic shocks (Chart 9).

## 🎯 Conclusion
The analysis clearly indicates that credit defaults are rarely caused by a single factor. They are a compounding result of **Macroeconomic Pressure (Inflation/Interest Rates)**, **Borrower Over-leverage (High Debt-to-Income)**, and **Historical Financial Indiscipline (Low CIBIL / High Delinquency)**. By utilizing the 12 engineered features, predictive models will have a robust, multi-dimensional view of credit risk.
