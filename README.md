# Supply Chain Performance & Risk Intelligence System
### End-to-End Analytics | Python · SQL · Power BI · AI Automation

![Dashboard](Dashboard.png)

---

## Project Overview

A complete end-to-end supply chain intelligence system analyzing 5,000 multi-channel orders across 6 Indian metro cities covering 2024–2025.
Built independently from data generation to AI report generation — uncovering ₹135 Crores of hidden revenue risk from lost shipments 
previously classified as pending orders.

---

## Problem Statement

A supply chain operation serving B2B, B2C and E-Commerce channels across India was experiencing delivery failures 
with no clear visibility into root causes, financial impact or supplier accountability.

Key questions answered:
- Which supplier is responsible for most failures?
- Which region carries the highest operational risk?
- How much revenue is at risk from lost shipments?
- Which channel needs urgent logistics intervention?

---

## Tech Stack

Layer              | Tools Used
---                | ---
Data Generation    | Python, NumPy, Pandas
Data Cleaning      | Python, Pandas
Analysis           | Python, SQL, SQLite3
Visualization      | Power BI, DAX
Environment        | Jupyter Notebook

---

## Key Findings

- On Time Delivery Rate  →  74.95%  (benchmark: 95%)
- Lost Shipment Rate     →   4.42%  (230 orders lost)
- Average Delay Days     →   7.43 days
- Average Defect Rate    →   7.50%
- Revenue At Risk        →  135 Crores

Critical Discovery:
230 orders marked as Pending were reclassified as Lost Shipments using days-overdue
business logic — revealing 135 Crores of unrecoverable revenue previously invisible in the data.

---

## Supplier Performance

Supplier    | Late Rate | Status
---         | ---       | ---
Supplier A  | 55%       | Critical
Supplier C  | 43%       | Critical
Supplier D  | 13%       | Warning
Supplier B  | 7%        | Good
Supplier E  | 3%        | Good

---

## Regional Risk Scores

Region      | Risk Score | Level
---         | ---        | ---
Bangalore   | 18.4       | High Risk
Delhi       | 17.6       | High Risk
Chennai     | 17.4       | Medium Risk
Mumbai      | 17.2       | Medium Risk
Kolkata     | 17         | Medium Risk
Hyderabad   | 16.5       | Low Risk

---

## Power BI Dashboard

KPI Cards:
On Time Rate · Lost Shipment Rate · Avg Delay Days · Avg Defect Rate · Revenue At Risk

Charts:
Supplier Late Rate · Channel Performance · Regional Risk Score · Revenue by Category · Shipping Efficiency 

Interactive slicers by Channel and Year.

---

## AI Automation Layer

Integrated AI into the reporting workflow by feeding SQL analysis results from the EDA_Analysis.xlsx workbook into ChatGPT.
Provided a structured prompt with supplier performance, regional risk, revenue and shipping data and generated a complete executive risk report
covering critical findings, root cause analysis, financial impact and actionable recommendations.

Result: Manual report writing replaced by AI-assisted
generation — reducing reporting time significantly.

---

## Top 3 Recommendations

1. Immediate — Reduce Supplier A order allocation by 40%. Shift volume to Supplier B and E.

2. Short Term — Switch Bangalore E-Commerce Electronics orders to Air shipping exclusively.

3. Strategic — Implement monthly supplier scorecard with penalty clauses for late rates above 10%.

---

## Project Files

- Supply_chain_dataset.ipynb       Phase 1 - Data Generation
- supply_chain_clean.ipynb         Phase 2 - Data Cleaning
- supply_chain_Analysis.ipynb      Phase 3 - SQL Analysis
- supply_chain_raw.csv             Raw dataset
- supply_chain_clean.csv           Cleaned dataset
- EDA_Analysis.xlsx                SQL query results
- Dashboard.png                    Power BI dashboard
- supply_chain_risk_report.docx    AI generated report

---

## Connect

Sushma Suvethan

LinkedIn: https://www.linkedin.com/in/sushma-suvethan-a215551a1/

---

Built with Python · Analyzed with SQL · Visualized with Power BI · Automated with AI
