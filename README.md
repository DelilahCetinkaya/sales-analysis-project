# Sales Data Analysis Project

## Overview
This project analyzes sales data using Excel and SQL.

## Tools Used
- Excel (Data Cleaning, Pivot Tables)
- SQLite (Data Analysis)
- VS Code

## Steps
1. Cleaned raw data in Excel
2. Created pivot tables for monthly revenue and top products
3. Imported data into SQLite database
4. Performed SQL analysis

## Key Insights
- Top products generate majority of revenue
- New York City has the highest sales
- Revenue trends show growth over time

## Sample Queries

Top Products:
SELECT "Product Name", SUM("Sales") AS revenue
FROM sales
GROUP BY "Product Name"
ORDER BY revenue DESC
LIMIT 10;

Top Cities:
SELECT City, SUM("Sales") AS revenue
FROM sales
GROUP BY City
ORDER BY revenue DESC
LIMIT 10;

## Visualizations

### Monthly Revenue Trend
![Revenue Chart](revenue_chart.png)

### Top 10 Products
![Top Products](top_products.png)