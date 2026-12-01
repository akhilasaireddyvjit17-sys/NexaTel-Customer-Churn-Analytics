# NexaTel Customer Churn Analytics

**Intern:** Akhila | **Role:** Junior Data Analyst | **Programme:** Internmo Data Analytics Internship

## Project overview
NexaTel is a telecom company losing customers at an increasing rate. This project cleans NexaTel's customer data, explores why customers leave, calculates key churn and revenue KPIs, and presents the findings in a Power BI dashboard and a management report for the Chief Customer Officer.

## Project phases
| Phase | Description | File |
|---|---|---|
| 1. Data Cleaning | Fixed 20 data quality issues across 24 tables (duplicates, dates, invalid emails/phones/PIN codes, GST, outliers, ages, orphan records) | Phase1_DataCleaning_Akhila.ipynb |
| 2. Exploratory Data Analysis | 10 charts exploring churn by tenure, segment, billing, complaints, region, network and campaigns | Phase2_EDA_Akhila.ipynb |
| 3. KPI Calculation | 10 KPIs: churn rate, retention, ARPU, MRR, CLV, FCR, resolution time, renewal rate, revenue lost, cohort retention | Phase3_KPIs_Akhila.ipynb |
| 4. Dashboard & Report | Data preparation, 5-page Power BI dashboard and 3-page management report | Phase4_DataPrep_Akhila.ipynb, Phase4_Dashboard_Akhila_NexaTel.pbix / .pdf, Phase4_Report_Akhila.docx / .pdf |

## Key findings
- 3,506 of 19,000 customers (18.5%) have churned; monthly churn rose from 0.44% (Apr 2025) to 1.26% (Mar 2026).
- 74.9% of customers in their first 3 months churned, compared with 8.3% after 3+ years.
- Churn rises from 15.1% (no unresolved complaints) to 48.3% (3+ unresolved); first-contact resolution is only 40.4% against a 78% target.
- Monthly-billing customers churn at 22.2% vs 7.9% for annual billing.
- 1,919 active customers are at risk, putting ₹9.67 lakh of monthly revenue in danger.

## Dashboard pages
1. Executive Overview
2. Customer & Segment
3. Service & Support
4. Network & Regional
5. Campaigns & Revenue

Screenshots: dashboard_1_executive.png to dashboard_5_campaigns.png

## Tools used
Python (pandas, matplotlib, seaborn) in Jupyter Notebook, Power BI Desktop, Microsoft Word

## Note
Raw and cleaned CSV data files are not included in this repository because of their size.