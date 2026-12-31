# Superstore-Sales-Analysis

## 1. Project Overview

This project focuses on analysing Superstore sales data to understand business performance across different regions, product categories, sub-categories, and customer segments.

The objective was to explore historical sales and profit data, identify meaningful business trends, evaluate performance, and derive actionable insights that could support data-driven business decisions.

This project demonstrates an end-to-end data analysis workflow using Microsoft Excel, SQL (PostgreSQL), Python (Pandas), and Power BI.

## 2. Project Objectives

- Analyse overall sales and profitability.
- Evaluate regional sales and profit performance.
- Identify the best-performing product categories and sub-categories.
- Analyse customer segment performance.
- Examine yearly sales trends.
- Identify data quality issues and clean the dataset.
- Derive meaningful business insights and recommendations.
- Develop an interactive Power BI dashboard to communicate findings.

## 3. Dataset Description

**Dataset:** Superstore Sales Dataset

The dataset contains historical Superstore sales records with information about orders, products, customers, geographical regions, sales, discounts, and profits.

- Total Records: 9,994
- Total Columns: 21
- Data Type: Structured tabular data

The dataset was used across Excel, PostgreSQL, and Python for data cleaning, querying, exploration, and analysis.

## 4. Tools and Technologies Used

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data cleaning, data quality checks, and preliminary analysis |
| PostgreSQL | SQL queries and business analysis |
| Python | Data analysis and exploratory data analysis |
| Pandas | Data manipulation and analysis |
| Matplotlib / Seaborn | Data visualization |
| Power BI | Interactive dashboard development |

## 5. Project Workflow

### Step 1: Data Cleaning and Preparation – Excel

- Inspected the original dataset.
- Checked for missing values and duplicate records.
- Corrected date formatting issues using Text to Columns.
- Converted dates into the appropriate date format.
- Validated the cleaned dataset.

### Step 2: SQL Analysis – PostgreSQL

- Imported the dataset into PostgreSQL.
- Performed business analysis using SQL queries.
- Used aggregation functions, filtering, grouping, sorting, and other SQL operations.
- Analysed sales, profit, product categories, customer segments, and regional performance.

### Step 3: Exploratory Data Analysis – Python

- Imported and inspected the dataset using Pandas.
- Checked data types and data quality.
- Performed exploratory data analysis.
- Analysed sales and profit distributions.
- Examined skewness and identified outliers using the Interquartile Range (IQR) method.
- Created visualizations to understand data patterns and distributions.

### Step 4: Dashboard Development – Power BI

Developed an interactive Power BI dashboard consisting of three pages:

- **Executive Overview:** Presented key performance indicators and an overview of business performance using six KPI cards.
- **Product Analysis:** Analysed product categories and sub-categories.
- **Customer Analysis:** Examined customer segment performance and related sales and profit metrics.

## 6. Key Business Insights

1. **Regional Performance:** The West region generated the highest sales and profit among all regions, indicating strong overall business performance.

2. **Product Category Performance:** Technology was the leading product category in terms of both sales and profit, highlighting its importance to the company's overall performance.

3. **Customer Segment Performance:** The Corporate segment generated the highest sales, whereas the Consumer segment contributed the highest profit. This indicates that the segment generating the most revenue was not necessarily the one generating the most profit.

4. **Annual Sales Trend:** Sales declined slightly from approximately $48K in 2014 to $47K in 2015. However, sales recovered to approximately $60K in 2016 and continued increasing to approximately $73K in 2017.

5. **Sub-Category Profitability:** Copiers recorded the highest average profit per dataset record among the analysed sub-categories, at approximately $817.91. Accessories followed at approximately $54.11.

6. **Sales Distribution:** Python analysis revealed substantial positive skewness in Sales (12.97), indicating a right-skewed distribution with some unusually high sales values.

7. **Profit Distribution:** Profit also showed positive skewness (7.56), indicating that the distribution contained some unusually high profit values.

8. **Outlier Detection:** Using the IQR method, 1,167 Sales records and 1,881 Profit records were identified as statistical outliers. These observations were identified for analytical understanding rather than automatically removed.

## 7. Business Recommendations

1. **Strengthen Regional Strategies:** Analyse the successful product mix, customer segments, and sales strategies in the West region. Consider applying relevant practices to improve performance in other regions.

2. **Prioritise Technology Products:** Continue monitoring the Technology category and evaluate opportunities to expand successful products while maintaining profitability.

3. **Improve Customer Segment Strategies:** Develop separate strategies for Corporate and Consumer customers. Understand the factors driving Corporate sales and Consumer profitability to improve overall business performance.

4. **Investigate Sales Growth Opportunities:** Examine the reasons behind the slight sales decline in 2015 and identify factors associated with the recovery in 2016 and 2017. Use these findings to support future sales planning.

5. **Evaluate Sub-Category Profitability:** Further investigate the profitability of Copiers and other high-performing sub-categories. Consider sales volume, demand, and consistency of profit before making inventory or promotional decisions.

6. **Monitor High-Value Transactions:** Investigate unusually high Sales and Profit observations to understand their contribution to overall business performance and ensure that they are valid business records.

## 8. Key Skills Demonstrated

- Data Cleaning and Data Validation
- Exploratory Data Analysis (EDA)
- Data Manipulation using Pandas
- SQL Querying and Business Analysis
- Data Aggregation and Statistical Analysis
- Outlier Detection using IQR
- Data Visualization
- Dashboard Development
- Business Insights and Recommendations

## 9. Conclusion

This project provided an opportunity to analyse Superstore sales data through multiple analytical tools and techniques.

By using Excel, PostgreSQL, Python, and Power BI, the project covered the complete data analysis process, from data cleaning and exploration to business analysis and dashboard development.

The analysis identified important patterns in regional performance, product category profitability, customer segments, and annual sales trends.

Overall, the project strengthened practical skills in data analysis, SQL, Python, visualization, and translating analytical findings into meaningful business recommendations.


**Tools Used:** Excel | PostgreSQL | Python | Pandas | Power BI
## Power BI Dashboard Screenshots

### Dashboard Overview
![Dashboard Overview](Superstore-Dashboard-Overview.png)

### Sales Analysis - Page 2
![Sales Analysis](Superstore-Sales-Analysis-Page-2.png)

### Sales Analysis - Page 3
![Sales Analysis](Superstore-Sales-Analysis-Page-3.png
