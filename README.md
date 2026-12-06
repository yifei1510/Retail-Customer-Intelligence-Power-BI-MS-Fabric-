# Internova Workspaces | Retail Customer Intelligence

I built a Microsoft Fabric Lakehouse and a four-page Power BI report for the Internova Workspaces internship. The project explores three questions a retail team can act on: What drove sales growth? How many customers came back? Which customers should be prioritised for follow-up?

In the 2025 reporting year, sales grew **20.30%** while average order value fell **6.21%**. Customers placed more orders, and a larger share of the previous year’s customers returned. The customer analysis also identified **9 high-priority accounts** for follow-up.

## Dataset

The project uses a historical Superstore retail dataset with **9,800 order lines**, representing **4,922 distinct orders**, **793 customers** and **2,261,536.78 in total sales**.

The transformation preserved sales amounts, order groupings, customer IDs and the number of days between ordering and shipping. All year references below use this simulated timeline.

## From raw CSV to Power BI

| Layer | What I built |
|---|---|
| Bronze | Stored the original retail CSV in OneLake as a reference for validation. |
| Silver | Used PySpark to parse dates, standardise data types and validate sales values and row counts. |
| Gold | Built a Delta star schema with one row per order line in the sales fact table. Five dimensions describe the customer, product, date, geography and shipping mode. |
| Reporting | Queried the Gold tables with T-SQL and used DAX measures in Power BI to analyse sales, order value, purchasing frequency and retention. |

## Data quality checks

- **Recovered 292 misread sales values.** Incorrect handling of quotation marks during CSV import understated sales by **24,403.62**. After correcting the parser, I reconciled the total of **2,261,536.78** across the Silver tables, Gold tables and Fabric SQL analytics endpoint.
- **Prevented duplicate sales in product joins.** I found **32 product IDs** associated with multiple product names. I created product keys that distinguished those records and verified that joining the dimensions preserved all **9,800 order lines**, with zero unmatched dimension keys.

<img width="1122" height="1402" alt="Internova Workspaces Retail Analytics Framework" src="https://github.com/user-attachments/assets/00b0b297-ccc4-4510-a84f-b22613861e8a" />


## Power BI report

| Report page | Analysis and findings |
|---|---|
| **Customer Performance Overview** | Tracked revenue, distinct orders, average order value and repeat purchasing. From 2024 to 2025, orders rose from **1,295 to 1,661**. That increase in volume explains how sales grew even as average order value fell from **463.47 to 434.71**. |
| **Customer Segmentation** | Scored customers using recency, frequency and monetary value (RFM): days since their last order, number of distinct orders and total spend. At the end of 2025, **115 customers** met the rule-based criteria for the at-risk segment. |
| **Customer Re-engagement** | Built a ranked worklist using changes in spending and purchase frequency. Of the 115 flagged customers, **27 spent less in 2025 than in 2024**, and **9 met the highest follow-up priority**. The worklist shows each customer’s sales change, days since last purchase and recommended action. |
| **Retention and Cohort Analysis** | Annual retention rose from **72.33% in 2023** to **86.93% in 2025**, when **552 of the 635 customers active in 2024** purchased again. A monthly cohort heatmap groups customers by their first observed purchase month and tracks subsequent purchases through month 12. |

## Exploring the project

- **Power BI report** — Open `Internova_Customer_Intelligence_Report.pbip` from the full Power BI project folder. Start with *Customer Performance Overview* for the sales trend, then use *Customer Re-engagement* to see the individual accounts behind the risk figures.
- **Dataset preparation** — `rebase_internova_dates.py` creates the simulated reporting dataset. To reproduce it, set `SOURCE` and `OUTPUT` to your local CSV paths and run `python rebase_internova_dates.py`. The script checks that row counts, distinct orders, customer counts, sales totals and shipping lead times are preserved.


<img width="776" height="466" alt="Screenshot 2026-12-05 163346" src="https://github.com/user-attachments/assets/8d689e7c-afd6-446d-9600-a68a014bae2f" />

<img width="734" height="423" alt="Screenshot 2026-12-06 153851" src="https://github.com/user-attachments/assets/ff884a41-1675-436b-8ec2-61ebff1308ad" />

<img width="744" height="420" alt="Screenshot 2026-12-06 153919" src="https://github.com/user-attachments/assets/cd6867f6-a63b-41d1-9b92-a2e11f12ae0a" />

<img width="743" height="417" alt="Screenshot 2026-12-06 154235" src="https://github.com/user-attachments/assets/d8e578b5-b8a1-4fec-9c61-992a5d70aded" />

