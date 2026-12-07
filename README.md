# Supermarket Sales Dashboard

A one-page Excel dashboard that shows how a supermarket performed from January to June 2026.

## The problem

The manager wanted to know:

- Which city earns the most revenue?
- Which product category earns the most?
- How does revenue change from month to month?
- What share of revenue does each category bring?

## The data

- Course dataset (fictional training data)
- Number of rows: 200 transactions
- Columns used: Transaction_ID, Date, City, Product_Category, Product_Name, Quantity, Revenue_NGN, Payment_Method, Customer_Type
- Time period: January to June 2026

## What I did

1. Checked the data and refreshed all PivotTables
2. Built four KPI cards: total revenue, total units sold, number of transactions, average revenue per transaction
3. Made four charts: revenue by city, revenue by category, monthly revenue, category share
4. Added City and Customer_Type slicers connected to every chart

## Dashboard

![Dashboard](Supermarket_dashboard.png)


## Key findings

- **Cities:** Ibadan earns the most (₦625,300, 25.1% of revenue). Lagos earns the least (₦408,950, 16.4%).
- **Categories:** Groceries brings in 53.7% of revenue (₦1,338,500). Beverages brings in only 8.5% (₦212,800).
- **Months:** March was the strongest month (₦685,900). February was the weakest (₦254,200).

## Recommendations

1. Because Groceries brings in 54% of revenue, I recommend keeping Groceries always in stock, so that the store does not lose its biggest sales.
2. Because Ibadan earns about 1.5 times what Lagos does from a similar number of sales, I recommend testing Ibadan's stock and offers in Lagos, so that the weakest city can grow.

## Limits

- Only 200 records over six months, so patterns may change with more data.
- This is fictional training data.
- Costs, stock levels and competitors are not in the data.


