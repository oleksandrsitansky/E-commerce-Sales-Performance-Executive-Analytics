# E-commerce Sales Performance — Executive Analytics

Interactive Tableau dashboard for monitoring e-commerce sales, profitability, customer and marketing indicators, product performance, and returns/fraud risk.

[Open the interactive dashboard on Tableau Public](https://public.tableau.com/shared/X5MYNC2TG?:display_count=n&:origin=viz_share_link)

## Project objective

The dashboard brings core commercial and operational metrics into one executive-level view. It helps users explore revenue, profit, orders, average order value, product categories, regions, campaigns, customer attributes, returns, refunds, and fraud-risk indicators.

## Dashboard pages

### 1. E-commerce Sales Performance

High-level overview of revenue, profit, order volume, average order value, profit margin, revenue and profit trends, and revenue distribution by category, region, and customer segment.

![E-commerce Sales Performance](./dashboard/E-commerce%20Sales%20Performance.png)

### 2. Customer & Marketing Performance

Customer and marketing view covering customer count, repeat-customer share, average customer lifetime value, order value, membership value, campaign revenue, discount-level profitability, and customer segmentation.

![Customer & Marketing Performance](./dashboard/Customer%20%26%20Marketing%20Performance.png)

### 3. Product & Category Performance

Product-focused view covering category count, units sold, average price, profit margin, category profitability, revenue share, price versus sales volume, and normalized category indices.

![Product & Category Performance](./dashboard/Product%20%26%20Category%20Performance.png)

### 4. Risk, Returns & Fraud Performance

Operational risk view covering return rate, refund rate, fraud-risk score, refunded revenue proxy, return/refund rates by category and customer segment, fraud-risk distribution, and return rate by discount band.

![Risk, Returns & Fraud Performance](./dashboard/Risk%2C%20Returns%20%26%20Fraud%20Performance.png)

## Key metrics

- Revenue: `SUM(Revenue_USD)`
- Profit: `SUM(Profit_USD)`
- Profit Margin: `SUM(Profit_USD) / SUM(Revenue_USD)`
- Number of Orders: `COUNTD(Order_ID)`
- Number of Customers: `COUNTD(Customer_ID)`
- Average Order Value: `SUM(Revenue_USD) / COUNTD(Order_ID)`
- Return Rate: `AVG(Return_Flag)`
- Refund Rate: `AVG(Refund_Flag)`
- Average Rating: `AVG(Customer_Rating)`
- Average CLV: `AVG(Customer_Lifetime_Value)`
- Ad Click Rate: `SUM(Ad_Click_Flag) / COUNT(Ad_Click_Flag)`

## Data

The source dataset is stored in:

`data/Ecommerce_Customer_Behavior_Dataset.csv`

It contains order-level records and includes customer demographics, product and order details, discounts, session behavior, traffic source, campaign type, ratings, returns, refunds, revenue, profit, CLV, risk-related fields, and purchase dates.

## Tableau workbook

The packaged workbook is available at:

`dashboard/E-commerce Sales Performance — Executive Analytics.twbx`

The workbook includes the embedded Hyper extract and the four dashboard pages above, presented through an executive analytics story.

## Project structure

```text
.
├── README.md
├── .gitignore
├── data/
│   └── Ecommerce_Customer_Behavior_Dataset.csv
└── dashboard/
    ├── E-commerce Sales Performance — Executive Analytics.twbx
    ├── E-commerce Sales Performance.png
    ├── Customer & Marketing Performance.png
    ├── Product & Category Performance.png
    ├── Risk, Returns & Fraud Performance.png
    └── link.md
```

## Tools

- Tableau Public
- Tableau Desktop / Tableau Workbook (`.twbx`)
- CSV data source

## Notes

- The dashboard is intended for exploratory and portfolio analysis.
- Monetary and customer-related fields should be validated against business definitions before being used for operational decisions.
