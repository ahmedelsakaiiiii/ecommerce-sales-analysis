# E-Commerce Sales Analysis

Exploratory data analysis (EDA) of e-commerce orders using Python, Pandas, and Matplotlib.

## What the Notebook Does
- Cleans column names and text fields (`product`, `category`).
- Parses `order_date` and reports invalid dates.
- Imputes missing `price` values using the product median (with global median fallback).
- Calculates `total`, revenue by category, top 5 products, monthly trend with MoM growth, and top days.
- Exports `outputs/summary_report.xlsx` and charts (`revenue_by_category.png`, `revenue_share_pie.png`, `monthly_revenue.png`).

## Note on Data
- `Unknown` in category charts represents orders with missing category values.
- Check whether `ecommerce_orders-v3.xlsx` contains sensitive data before uploading it to a public repository.
