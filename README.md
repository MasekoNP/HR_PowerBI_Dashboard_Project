# HR Analytics & Employee Attrition Dashboard

## 📌 Project Overview
This repository contains an end-to-end **HR Analytics & Attrition Dashboard** built in **Power BI** with data transformation executed in **Power Query**. The dashboard analyzes employee demographics, tenure, salary brackets, and job role satisfaction to identify key drivers of workforce turnover and inform targeted retention strategies.

---

## 📊 Executive Summary / Key Metrics
* **Total Workforce:** 1,417 Employees
* **Active Headcount:** 1,186 Employees
* **Attrition Count:** 231 Employees
* **Overall Attrition Rate:** 16.3%
* **Average Age:** 36.94 years
* **Average Experience:** 7.04 years

---

## 🛠️ Data Engineering & Power Query Pipeline (ETL)

The underlying dataset (`HR_Analytics-4`) consists of **38 columns and 1,000+ rows**. Data cleaning, deduplication, and conditional logic were implemented in Power Query prior to data modeling:

### Key Applied Steps:
1. **Header Promotion & Type Standardisation:** Promoted initial raw headers and updated data types for numeric and text fields (`Changed Type`, `Changed Type1`).
2. **Data Cleansing:** Executed `Removed Top Rows`, `Removed Duplicates`, and `Filtered Rows` to clean raw entries. Standardized categorical values using `Replaced Value`.
3. **Custom Conditional Column (`AttritionCount`):**
   Created a binary numeric metric using Power Query M code to streamline downstream measure calculations and visual aggregations:
   ```m
   = Table.AddColumn(#"Changed Type1", "AttritionCount", each if [Attrition] = "Yes" then 1 else 0)
   ```

---

## 📈 Key Insights & Findings

### 1. Departmental Turnover
* **Administration** experiences the largest percentage share of overall attrition at **36% (84 departures)**.
* **Sales** represents **23% (52 departures)**.
* **Operations** maintains the largest total headcount (512 staff) with an attrition count of **43 (19%)**.

### 2. Demographic & Experience Patterns
* **Age Distribution:** Employees aged **26–35** form the largest demographic (588 staff) and experience significant churn.
* **Gender Breakdown:** Male employees account for **63.2% (146)** of departures versus **36.8% (85)** female.
* **Tenure Vulnerability:** Departure rates peak sharply for employees with **1 to 2 years** of total experience (~40 departures).

### 3. Salary & Role Drivers
* **Salary Bands:** The **6–10 LPA** bracket has the highest attrition volume (**73 departures** out of 399 employees), followed by **0–3 LPA** (**61 departures**).
* **High-Risk Roles:**
  * `Laboratory Technician`: **59** departures
  * `Sales Executive`: **56** departures
  * `Research Scientist`: **45** departures

---

## 💡 Recommended HR Action Plan
1. **Targeted Early-Tenure Onboarding:** Implement structured 30/60/90-day retention programs for employees in their first 2 years.
2. **Compensation Review:** Evaluate market competitiveness for the **6–10 LPA** salary slab and mid-tier operational roles.
3. **Departmental Engagement Audits:** Conduct targeted exit interviews and workplace surveys within **Administration** and **Sales** to address non-monetary causes of turnover.

---
