# 🏦 Banking Loan Analytics Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Microsoft Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Data Analytics](https://img.shields.io/badge/Data%20Analytics-FF6B00?style=for-the-badge)

## 1. Project Overview

The **Banking Loan Analytics Dashboard** is an end-to-end data analytics project developed using Microsoft Excel and Power BI.

Microsoft Excel was used for data cleaning and preprocessing, while Power BI was used for data modeling, DAX calculations, and interactive dashboard development.

This project focuses on analyzing loan disbursements, collections, branch-level revenue, customer demographics, loan status, and credit risk metrics across different regions of India.

The dashboard provides business insights into lending performance, repayment trends, and loan portfolio distribution.

## 2. Key Performance Indicators (KPIs)

### Dashboard 1 – Executive Overview

- **Total Loan Amount:** ₹750.97 Million
- **Total Loans:** 65,535
- **Total Collection:** ₹814.9 Million
- **Disbursement Period:** 2016–2020
- **Geographic Analysis:** State-wise loan distribution across India.

### Dashboard 2 – Branch Performance & Risk Analysis

- **Unverified Loans:** 16.9K
- **Delinquent Loan Rate:** 10.6%
- **Default Loan Rate:** 2.2%

**Age Group-Wise Loan Distribution:**

| Age Group | Loan Volume |
|---|---:|
| 26–35 | 24K |
| 36–45 | 21K |
| 46–55 | 12K |
| 18–25 | 8K |
| 56–63 | 2K |

**Loan Status Distribution:**

- Active Loan: 36K
- Fully Paid: 16K
- Net-Off: 6K
- Transferred: 3K
- Paid Off: 2K
- Insurance Paid Off: 1K
- Cancelled: 1K
- NPA: 1K
- Write Off: 0K (rounded)

**Loan Maturity Distribution:**

- 36 Months: 46K
- 60 Months: 20K

**Branch-Wise Revenue Performance:**

- **Total Portfolio Revenue:** ₹163.20 Million
- Fee Revenue: ₹1.30 Million
- Interest Revenue: ₹161.89 Million

**Top Performing Branches:**

| Branch | Revenue |
|---|---:|
| Mathura | ₹55.42 L |
| Fatehgarh Sahib | ₹51.97 L |
| Haridwar | ₹48.68 L |
| Sangrur | ₹46.30 L |
| Patiala | ₹45.06 L |

### Dashboard 3 – Credit Grade & Monthly Trends

- **Total Interest Earned:** ₹155.3 Million
- **Default Loan Count:** 7,106
- **Delinquent Client Count:** 1,020

**Credit Grade Distribution:**

| Credit Grade | Loan Volume | Percentage |
|---|---:|---:|
| Grade A | 25.82K | 39.40% |
| Grade B | 12.02K | 18.34% |
| Grade C | 10.09K | 15.39% |
| Grade D | 8.10K | 12.36% |
| Grade E | 5.31K | 8.10% |
| Grade F & G | 2.84K | 4.34% |
| Other / Remaining | - | 2.07% |

**Product Group-Wise Loan Distribution:**

- XLG: 57K
- XL: 6K
- XTL: 3K
- XLS: Less than 1K
- IML: Less than 1K

**Monthly Disbursement Trend:**

- Highest Disbursement: March – ₹146M
- Second Highest: September – ₹107M
- Lowest Disbursement: April – ₹17M

## 3. Tools & Technologies

- **Microsoft Excel:** Data cleaning, preprocessing, and data preparation.
- **Power Query:** Data transformation and data type management.
- **Power BI:** Data modeling and interactive dashboard development.
- **DAX:** KPI calculations and business metrics.
- **Data Visualization:** Charts, tables, KPI cards, and interactive slicers.

## 4. Project Workflow

### Step 1 – Data Cleaning & Preparation

- Handled missing values and duplicate records.
- Standardized date and currency formats.
- Created customer age groups.
- Standardized branch names, state names, loan status, and product categories.
- Prepared the cleaned dataset for Power BI.

### Step 2 – Data Modeling & Transformation

- Imported the cleaned Excel dataset into Power BI.
- Used Power Query for data transformation.
- Structured the dataset for analysis.
- Created DAX measures for loan amount, collections, interest revenue, and risk metrics.

### Step 3 – Dashboard Development

- Developed three interactive dashboard pages.
- Created KPI cards for important business metrics.
- Added slicers for State Name, Disbursement Year, Branch Name, Loan Status, Month, and Credit Grade.
- Designed charts for loan distribution, branch performance, credit grades, and monthly trends.

## 5. Dashboard Previews

### Dashboard 1 – Executive Overview & Geographic Distribution

Provides an overview of loan amounts, collections, total loans, and state-wise loan distribution.

![Dashboard 1 - Executive Overview](Dashboard_1_Executive_Overview.png)

---

### Dashboard 2 – Branch Performance & Risk Analytics

Analyzes branch-level revenue, unverified loans, delinquency, defaults, customer age groups, loan status, and maturity distribution.

![Dashboard 2 - Branch Performance and Risk Analysis](Dashboard_2_Branch_Performance_Risk_Analysis.png)

---

### Dashboard 3 – Credit Grade & Disbursement Trends

Displays interest revenue, default counts, delinquent clients, credit grade distribution, product groups, and monthly disbursement trends.

![Dashboard 3 - Credit Grade and Monthly Trends](Dashboard_3_Credit_Grade_Monthly_Trends.png)

---

## 6. Key Business Insights

1. **Seasonal Disbursement Trends:** March recorded the highest loan disbursement at ₹146M, followed by September at ₹107M. April recorded the lowest disbursement at ₹17M.

2. **Loan Verification Opportunity:** Approximately 16.9K loans are classified as unverified. Improving verification processes may help strengthen loan portfolio monitoring.

3. **Customer Demographics:** Customers aged 26–45 account for approximately 45K loans, representing around 68.7% of the total loan portfolio.

4. **Product Concentration:** The XLG product group represents approximately 87% of total loans, indicating a significant concentration in this category.

5. **Loan Tenure:** 36-month loans account for approximately 46K records, compared with 20K for 60-month loans.

## 7. Repository Structure

```text
Banking-Loan-Analytics-Dashboard/
│
├── Banking Loan Analytics Dashboard.pbix
│
├── Banking_Loan_analytics_data.xlsx
│
├── Dashboard_1_Executive_Overview.png
│
├── Dashboard_2_Branch_Performance_Risk_Analysis.png
│
├── Dashboard_3_Credit_Grade_Monthly_Trends.png
│
└── README.md
```

## 8. How to Use This Project

1. Clone this repository or download the project files.
2. Download `Banking Loan Analytics Dashboard.pbix` and `Banking_Loan_analytics_data.xlsx`.
3. Open the Power BI file using Microsoft Power BI Desktop.
4. If required, update the Excel data source path in Power BI.
5. Use the interactive slicers to explore loan performance across states, branches, months, years, loan statuses, and credit grades.

## 9. Conclusion

This project demonstrates how Microsoft Excel and Power BI can be used to analyze banking loan data and develop an interactive business intelligence dashboard.

It provides insights into loan disbursements, collections, branch performance, customer demographics, and credit risk metrics to support data-driven business decisions.
