# Financial Analysis Dashboard (Power BI)

An interactive Power BI dashboard for exploring financial transactions by time, status, customer segment, state, transaction type and gender.

## Objective
To give a single view of transaction value, volume, fees and tax, and to show where the money comes from and how many transactions do not succeed.

## Dataset
- **finance_transactions:** 50,000 transactions from January 2023 to April 2026, in INR
- **customers:** 5,000 customers with gender, location, occupation, segment and income

## Data Model
`finance_transactions` connects to `customers` on `customer_id` and to a DAX `Calendar Table` on the transaction date (both many-to-one).

## Key Metrics (2023)

| Metric | Value |
|---|---|
| Total Amount | ₹137.07M |
| Total Transactions | 15K |
| Average Transaction Value | ₹9.12K |
| Total Fees | ₹216.56K |
| Total Tax | ₹38.98K |

Amount figures include successful, failed and pending transactions.

## Features
- KPI cards with previous-year comparison
- Slicers for Year, Dynamic Metric (field parameter), Occupation and Merchant Category
- Monthly trend of transaction amount
- Breakdown by transaction status, customer segment, state and gender
- Transaction type table with amount, fees, tax and count
- Record-level transaction table
- Page navigation buttons

## Key Insights
- **Status by value:** 85.6% (₹117.3M) succeeded, 10.3% (₹14.2M) failed and 4.0% (₹5.5M) are pending.
- **Customer segments:** Retail leads with about ₹74M, more than half of the total, followed by Premium (₹25M) and SME (₹23M).
- **States:** Maharashtra (₹19.9M), Karnataka (₹16.3M) and Gujarat (₹15.0M) are the top three.
- **Transaction types:** Loan EMI (₹38.7M) and Transfer (₹36.5M) contribute the most.
- **Monthly trend:** May was the highest month (₹12.35M) and October the lowest (about ₹10.5M).
- **Gender:** The split is nearly even, with Female at 51.1% and Male at 48.9%.

## Tools Used
- Power BI Desktop
- DAX

## How to Use
1. Clone or download this repository.
2. Open `Financial_Analysis_project_Dashboard.pbix` in Power BI Desktop.
3. Use the slicers to filter the data and the buttons to switch pages.

## Author
**Ayush Kumar Shrivastava**
M.Sc. Data Science, Vellore Institute of Technology

## Preview

overview Analysis Snapshot - (https://github.com/Ayush110302/Financial-Analysis-Dashboard-Power-BI-/blob/main/Snapshot%20of%20Dashboard.png)
