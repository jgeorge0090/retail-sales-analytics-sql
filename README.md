# Retail Sales Analytics Database

A SQL project demonstrating database design and business intelligence queries for a multi-store retail operation. Built with SQLite.

## Project Overview

This project models a regional retail chain with 5 store locations across the Northeast. The database tracks customers, products, orders, and inventory, then uses analytical SQL to answer real business questions like revenue trends, customer lifetime value, and inventory planning.

## Schema

| Table | Purpose |
|-------|--------|
| `customers` | Customer profiles with loyalty tier segmentation |
| `categories` | Product categories grouped by department |
| `products` | Product catalog with pricing and stock levels |
| `stores` | Store locations with regional grouping |
| `orders` | Order headers linking customers to stores |
| `order_items` | Line items with quantity, price, and discounts |

## Analysis Queries

| # | Query | Business Question |
|---|-------|-------------------|
| 1 | Monthly Revenue Trend | How is revenue tracking month over month? |
| 2 | Top Products by Profit Margin | Which products generate the most profit? |
| 3 | Customer Lifetime Value | Who are our highest-value customers? |
| 4 | Store Performance Comparison | Which locations are outperforming? |
| 5 | Department Revenue Breakdown | What percentage of revenue comes from each department? |
| 6 | Customer Retention Segments | What is our repeat purchase rate? |
| 7 | Inventory Alert | Which products need restocking? |
| 8 | Month-over-Month Growth | Where is revenue accelerating or slowing? |
| 9 | Loyalty Tier Analysis | Do loyalty tiers reflect actual spending? |
| 10 | Cross-Sell Analysis | Which products are frequently bought together? |

## SQL Techniques Used

- Joins (INNER, LEFT)
- - Aggregate functions (SUM, COUNT, AVG, MIN, MAX)
  - - Window functions (LAG)
    - - Common Table Expressions (CTEs)
      - - Subqueries and correlated subqueries
        - - CASE expressions
          - - String functions and date formatting
            - - CHECK constraints and foreign keys
             
              - ## How to Run
             
              - ```bash
                # Create the database and load everything
                sqlite3 retail_analytics.db < 01_schema.sql
                sqlite3 retail_analytics.db < 02_seed_data.sql

                # Run the analysis queries
                sqlite3 -header -column retail_analytics.db < 03_analysis_queries.sql

                # Or open interactively
                sqlite3 -header -column retail_analytics.db
                ```

                ## Tools

                - SQLite 3
                - - Compatible with PostgreSQL and MySQL with minor syntax adjustments (date functions, string concatenation)
                 
                  - ## Author
                 
                  - Joshua George
