# SQL Data Analytics Project: Exploratory and Advanced Analysis

A SQL analytics project that explores a sales dataset and answers business questions about customers, products and sales performance. It moves from basic exploration (what's in the data) to advanced analysis (trends, running totals, performance, segmentation and reporting) using SQL Server.

> Built while following the SQL Data Analytics course by [Data With Baraa](https://www.youtube.com/@DataWithBaraa). All queries in this repository are ones I wrote and ran myself.

---

## Objectives

- Understand the structure and content of the data before analyzing it
- Measure key business metrics such as sales, orders, quantity and price
- Find patterns in sales over time, across products and across customer groups
- Build reusable SQL reports that business users can read directly

## Analysis roadmap

The project has two parts and twelve steps.

### Part 1: Exploratory Data Analysis (EDA)

| # | Step | What I did |
|---|------|-----------|
| 1 | Database exploration | Reviewed tables and columns to understand the data structure |
| 2 | Dimensions exploration | Listed the distinct values of dimensions such as country, category and product |
| 3 | Date exploration | Found the date range of the data using MIN, MAX and DATEDIFF |
| 4 | Measures exploration | Calculated key totals and averages (sales, quantity, price, orders) |
| 5 | Magnitude analysis | Compared measures across dimensions, e.g. total sales by country |
| 6 | Ranking analysis | Found top and bottom performers, such as best and worst products |

### Part 2: Advanced Analytics

| # | Step | What I did |
|---|------|-----------|
| 7 | Change over time | Tracked trends in measures by year and month |
| 8 | Cumulative analysis | Built running totals and moving averages with window functions |
| 9 | Performance analysis | Compared current values against averages and previous periods |
| 10 | Part-to-whole | Calculated each category's share of total sales |
| 11 | Data segmentation | Grouped customers and products into segments with CASE WHEN |
| 12 | Reporting | Combined the analysis into reusable SQL reports |

## SQL concepts used

- **Aggregations:** SUM, AVG, COUNT, MIN, MAX
- **Window functions:** running totals, moving averages, ranking, year-over-year comparisons
- **CTEs and subqueries:** for multi-step calculations
- **CASE WHEN:** for segmentation and categorization
- **Joins and date functions:** DATEDIFF, DATETRUNC, and others

## Example questions answered

- What are the total sales by country and by product category?
- Which products and customers are the top and bottom performers?
- How have sales changed by year and month?
- What is the running total of sales over time?
- How does each product perform compared with its average and with the previous year?
- Which categories contribute the most to total sales?
- How are customers and products distributed across segments?

## Tools

- SQL Server
- SQL

## What I learned

- Why exploring the data first prevents wrong conclusions later
- How window functions make running totals and period comparisons simpler
- How to turn raw numbers into segments and reports that business users can act on

## Repository contents

```
├── README.md
└── scripts/
    ├── 01_database_exploration.sql
    ├── 02_dimensions_exploration.sql
    ├── 03_date_exploration.sql
    ├── 04_measures_exploration.sql
    ├── 05_magnitude_analysis.sql
    ├── 06_ranking_analysis.sql
    ├── 07_change_over_time.sql
    ├── 08_cumulative_analysis.sql
    ├── 09_performance_analysis.sql
    ├── 10_part_to_whole.sql
    ├── 11_data_segmentation.sql
    └── 12_reporting.sql
```

## About me

**Faiq Ali** | Data Analyst (SQL, Power BI, Excel)
LinkedIn: [linkedin.com/in/faiq-ali-2b728a29b](https://www.linkedin.com/in/faiq-ali-2b728a29b/)
