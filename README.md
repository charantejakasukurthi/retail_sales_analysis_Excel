# Retail Sales Analysis (Excel Dashboard)

## Business Problem
A UK online gift shop wants to know which products, countries, months and customers drive its sales.

## Data
- Source: [Online Retail II (UCI / Kaggle)](https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci)
- About 1 million rows, Dec 2009 to Dec 2011
- Columns: Invoice, StockCode, Description, Quantity, InvoiceDate, Price, Customer ID, Country

## Data Cleaning
- About 237,000 rows had no Customer ID (kept for sales analysis, excluded from customer analysis)
- About 22,700 rows were returns (labelled "Return" and excluded from sales)
- About 5,700 non-product rows (postage, fees, adjustments, test rows) were labelled and excluded
- Created Sales = Quantity x Price

## Key Findings
1. Regency Cakestand 3 Tier is the top product (339K sales).
2. The UK gives 85.5% of all sales, so the business depends on one market.
3. Sales peak every November, and the build-up starts in September.
4. The top 10 customers give about 16% of sales from known customers.

## Recommendations
- Stock the best products before September.
- Grow Ireland, the Netherlands and Germany to reduce dependence on the UK.
- Keep the top customers happy with special offers.

## Dashboard
![Dashboard](Dashboard.png)

## Tools
Excel: formulas (IF, OR), pivot tables, pivot charts, slicers, timeline
