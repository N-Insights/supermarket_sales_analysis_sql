# Supermarket Sales Analysis 📊

![SQL](https://img.shields.io/badge/SQL-MySQL%20%7C%20MariaDB-blue)
![Data Analytics](https://img.shields.io/badge/Field-Data%20Analytics-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 1. Project Overview

This project focuses on analysing supermarket sales data using **MySQL** to identify sales trends, evaluate branch performance, understand customer purchasing behaviour and generate meaningful business insights.

The analysis uses SQL queries to explore transaction records, calculate business metrics, compare product-line performance and examine customer behaviour.

The main objective is to demonstrate practical SQL skills and apply data analysis techniques to answer real-world business questions.

## 2. Project Objectives

The key objectives of this project are:

- Explore and understand the supermarket sales dataset.
- Calculate overall sales and transaction metrics.
- Compare revenue performance across supermarket branches.
- Identify the highest- and lowest-revenue product lines.
- Analyse customer purchasing behaviour.
- Examine payment method preferences.
- Categorise transactions based on transaction value.
- Analyse daily sales performance.
- Perform basic data quality checks.
- Translate SQL query results into meaningful business insights.

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| MySQL / MariaDB | SQL queries and data analysis |
| phpMyAdmin | Database management and query execution |
| SQL | Data exploration, filtering, aggregation and analysis |
| GitHub | Project documentation and version control |

## 4. Dataset Overview

The dataset contains supermarket transaction records with information about sales, customers, products and payment methods.

**Dataset size:** 1,000 transaction records.

### Key Variables

| Column | Description |
|---|---|
| Invoice ID | Unique transaction identifier |
| Branch | Supermarket branch |
| City | City where the branch is located |
| Customer type | Member or Normal |
| Gender | Customer gender |
| Product line | Product category |
| Unit price | Price per product unit |
| Quantity | Number of products purchased |
| Tax 5% | Tax amount |
| Total | Total transaction value |
| Date | Transaction date |
| Time | Transaction time |
| Payment | Payment method |
| COGS | Cost of goods sold |
| Gross margin percentage | Gross margin percentage |
| Gross income | Gross income from the transaction |
| Rating | Customer rating |

**Data preparation note:** The original `Date` column was stored as VARCHAR. The `STR_TO_DATE()` function was used to convert text-based dates into date values during analysis.

## 5. SQL Skills Demonstrated

The project applies the following SQL concepts:

### Data Exploration
- `SHOW TABLES`
- `DESCRIBE`
- `SELECT`
- `DISTINCT`
- `LIMIT`
- `COUNT`

### Data Filtering and Sorting
- `WHERE`
- `ORDER BY`
- `AND`
- `OR`
- `IN`
- `BETWEEN`
- `LIKE`

### Aggregate Functions
- `SUM()`
- `AVG()`
- `MIN()`
- `MAX()`
- `COUNT()`
- `ROUND()`

### Grouping and Conditional Analysis
- `GROUP BY`
- `HAVING`
- `CASE WHEN`

### Date Analysis
- `STR_TO_DATE()`
- Daily sales aggregation

### Data Quality Checks
- Missing-value checks
- Duplicate invoice identification
- Unique invoice verification

## 6. Business Analysis and Key Findings

### 6.1 Overall Business Performance

| Business Metric | Result |
|---|---:|
| Total Transactions | 1,000 |
| Total Sales Revenue | 322,755.31 |
| Average Transaction Value | 322.76 |
| Highest Transaction Value | 1,000.00 |
| Lowest Transaction Value | 10.68 |

**Insight:**

The supermarket recorded 1,000 transactions and generated total sales revenue of 322,755.31. The average transaction value was 322.76.

### 6.2 Branch Performance Analysis

| Branch | Total Revenue |
|---|---:|
| C | 110,441.43 |
| A | 106,161.08 |
| B | 106,152.80 |

**Key Findings:**

- Branch C generated the highest revenue, with 110,441.43.
- Branch A and Branch B generated almost identical revenue.
- Revenue contributions were relatively evenly distributed across the three branches.

**Branch Revenue Comparison**

![Branch Revenue Comparison](results/branch_performance.PNG)

**Branch Revenue Distribution**

![Branch Revenue Chart](results/branch_performance_chart.png)

**Business Recommendation:**

Investigate the factors contributing to Branch C's higher revenue and identify practices that could potentially improve the performance of the other branches.

### 6.3 Product-Line Revenue Analysis

| Product Line | Total Revenue |
|---|---:|
| Food and beverages | 56,110.38 |
| Sports and travel | 55,120.71 |
| Electronic accessories | 54,337.53 |
| Fashion accessories | 54,203.25 |
| Home and lifestyle | 53,789.70 |
| Health and beauty | 49,193.74 |

**Product-Line Revenue Comparison**

![Product Line Revenue](results/product_line_revenue.PNG)

**Key Findings:**

- Food and beverages generated the highest sales revenue.
- Sports and travel ranked second.
- Health and beauty generated the lowest sales revenue.
- Revenue was relatively evenly distributed across the six product lines.

**Business Recommendation:**

Investigate customer demand, product availability and pricing in the health and beauty category to identify opportunities to improve its sales performance.

### 6.4 Customer Behaviour Analysis

The average transaction value differed between the two customer types.

| Customer Type | Average Transaction Value |
|---|---:|
| Member | 327.60 |
| Normal | 317.90 |

**Key Finding:**

Members recorded a higher average transaction value than normal customers.

**Business Recommendation:**

The supermarket could investigate customer purchasing patterns and evaluate whether membership-related promotions encourage higher spending.

## 7. Data Quality and Validation

The following data quality checks were included:

- Checking missing values across dataset columns.
- Identifying duplicate invoice IDs.
- Comparing the total number of records with unique invoice IDs.
- Checking the Date column data type.
- Converting text-based dates into proper date values for analysis.

These checks help assess the reliability and consistency of the dataset before interpreting the results.

## 8. Business Recommendations

Based on the findings obtained from the analysis, the following recommendations are proposed:

1. **Improve branch performance:** Investigate the factors contributing to Branch C's higher revenue and consider applying successful practices to other branches.

2. **Monitor product-line performance:** Continue monitoring the performance of all six product categories and investigate the lower revenue generated by health and beauty.

3. **Understand customer behaviour:** Examine purchasing differences between members and normal customers to improve customer engagement strategies.

4. **Monitor sales trends:** Use daily sales analysis to identify changes in sales activity and support operational planning.

5. **Support data-driven decisions:** Regularly monitor sales, transaction values and customer ratings to identify opportunities for improvement.

## 9. Repository Structure

```text
supermarket_sales_analysis_sql/
│
├── README.md
│
├── supermarket_sales.sql
│
├── insights/
│   └── business_insights.md
│
└── results/
    ├── .gitkeep
    ├── branch_performance.PNG
    ├── branch_performance_chart.png
    └── product_line_revenue.PNG
```

## 10. Project Files

| File | Description |
|---|---|
| `supermarket_sales.sql` | Complete SQL queries used for the analysis |
| `insights/business_insights.md` | Detailed business findings and recommendations |
| `results/` | Screenshots of selected SQL results and visualisations |

## 11. Conclusion

This project provided practical experience in using SQL for data exploration, filtering, aggregation and business analysis.

By analysing supermarket sales records, the project identified differences in branch performance, product-line revenue and customer purchasing behaviour.

The findings demonstrate how SQL can be used to transform raw transaction data into meaningful information that supports business decision-making.

## 12. Author

**N-Insights**

An educational data analytics portfolio project developed to strengthen practical SQL and business analysis skills.

**Areas of Interest:** Data Analytics | Data Science | Business Intelligence

---

*Thank you for visiting this project!*
