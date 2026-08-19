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
