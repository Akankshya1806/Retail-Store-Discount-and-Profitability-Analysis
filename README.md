# Retail Discount Effectiveness & Profitability Analysis | Power BI

## Project Overview

This project analyzes the relationship between discounts, sales, and profitability using the Global Superstore dataset. The objective is to understand whether offering higher discounts actually improves business performance or negatively impacts profit.

The analysis identifies discount patterns, regional performance, and product categories that influence overall profitability, helping businesses make better pricing and discount-related decisions.

## Business Problem

The company offers different discounts to increase sales, but higher sales do not always translate into higher profits.

The business wants to understand:
- How do different discount levels affect sales and profit?
- Which discount levels are associated with lower profitability?
- Which regions contribute most to sales?
- Which product sub-categories generate higher or lower profits?
- How can discount strategies be optimized to improve profitability?

## Project Objectives

- Analyze the relationship between discounts, sales, and profit.
- Identify discount levels associated with reduced profitability.
- Evaluate regional sales performance.
- Analyze product sub-category profitability.
- Provide data-driven recommendations to improve business profitability.

## Tools & Technologies

- **Power BI** – Dashboard development and visualization
- **Power Query** – Data cleaning and transformation
- **DAX** – Calculated measures and KPIs
- **Data Modeling** – Fact and dimension tables
- **CSV** – Dataset source

## Dataset Information

**Dataset:** Global Superstore Dataset

**Source:** Kaggle – Global Superstore Dataset by Fatih İlhan

- Total Records: 51,290
- Total Columns: 27

### Important Columns

| Column | Description |
|---|---|
| Order ID | Unique order identifier |
| Order Date | Date of customer order |
| Customer ID | Unique customer identifier |
| Product Name | Name of the product |
| Category | Product category |
| Sub-Category | Product sub-category |
| Region | Sales region |
| Sales | Revenue generated |
| Profit | Profit earned |
| Discount | Discount offered |
| Quantity | Number of products sold |
| Segment | Customer segment |

## Project Workflow

### 1. Data Cleaning & Transformation
- Imported the Global Superstore dataset into Power BI.
- Used Power Query for data cleaning and transformation.
- Reviewed data types and column consistency.
- Prepared the data for analysis.

### 2. Data Modeling
Created a structured data model using fact and dimension tables.

**Fact Table:**
- Fact_Sales

**Dimension Tables:**
- Dim_Customer
- Dim_Product
- Dim_Geography
- Dim_Calendar

Established relationships between the tables to support efficient analysis.

### 3. DAX Measures & KPI Development

Used DAX to create meaningful business measures and perform time-based analysis.

Key analytical areas included:
- Sales
- Profit
- Profit Margin
- Discount Analysis
- Time Intelligence (YTD, MTD, QTD)

### 4. Dashboard Development

Developed an interactive Power BI dashboard to analyze business performance.

**Key Visualizations:**
- Sales and Profit by Discount Band
- Sales and Profit Margin by Discount Band
- Sales by Region
- Profit by Sub-Category

## Business Insights & Recommendations

The dashboard helps identify:

- Discount levels where profitability may be negatively affected.
- Differences between sales performance and actual profit generation.
- Regions contributing significantly to overall sales.
- Product sub-categories that require profitability improvement.

**Recommendations:**
- Review discount strategies for low-profit transactions.
- Avoid offering excessive discounts without evaluating their impact on profit margins.
- Focus on improving the profitability of weaker product sub-categories.
- Use regional performance analysis to support business decisions.

## Project Files

- `Retail_Discount_Profitability Analysis.pbix` – Power BI dashboard file.
- `superstore.csv` – Original dataset.

## Conclusion

This project demonstrates how Power BI can be used to transform raw retail data into meaningful business insights. By analyzing discounts, sales, and profitability, the project supports better pricing decisions and helps businesses focus on sustainable profit growth.

## Author

**Akankshya Acharya**

Asp
