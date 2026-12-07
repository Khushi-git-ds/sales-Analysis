
# Sales Analysis – Power BI Dashboard

## Project Overview

**Sales Analysis Dashboard** is an interactive Power BI project designed to analyze sales performance, profitability, product contribution, discount patterns, and business trends over time.

The project focuses on transforming raw sales transaction data into meaningful business insights through interactive visualizations and comparative analysis.

The dashboard helps evaluate product performance, identify top and bottom-performing products, understand sales trends, examine the relationship between profit and net sales, and compare business performance across different periods.

The analysis covers sales transactions from 2020 to 2024, providing insights into product-level performance and changes in business metrics over time.

---

## Live Power BI Dashboard

Explore the interactive dashboard:

[**View Sales Analysis Power BI Dashboard**](https://app.powerbi.com/links/SsOkXdfpzM?ctid=80e8517a-22e7-411f-a9be-edfbbc275d01&pbi_source=linkShare)

---

## Problem Statement

Businesses generate large volumes of sales transaction data, making it difficult to identify high-performing products, monitor profitability, evaluate promotional discounts, and understand changes in sales performance over time.

Without proper analysis, identifying products that contribute significantly to revenue and recognizing underperforming products becomes challenging.

The objective of this project is to analyze sales data using Power BI and develop an interactive dashboard that helps stakeholders monitor business performance and make data-driven decisions.

The dashboard aims to answer the following business questions:

- Which products generate the highest and lowest net sales?
- Which products contribute the most and least to overall profit?
- Which products have the highest and lowest sales quantities?
- How do sales trends change over different periods?
- What is the relationship between net sales and profit?
- How do different promotional categories compare in terms of discounts?
- How do total sales, profits, and quantities change between selected date ranges?
- How do sales and order volumes vary across different cities?
- Which products and time periods require further business attention?

---

## Steps Followed

### 1. Data Understanding

- Examined the sales dataset to understand its structure and available attributes.
- Identified important fields related to orders, customers, products, promotions, dates, sales, discounts, profits, and quantities.
- Reviewed transaction-level records to understand the relationship between sales and product performance.
- Identified key business metrics required for the analysis.

### 2. Data Preparation & Transformation

- Reviewed the dataset structure and column information.
- Examined transaction dates and numerical sales-related fields.
- Organized relevant attributes for product-level and time-based analysis.
- Prepared data for interactive filtering and visualization.
- Structured the information to support comparisons across products, promotions, and time periods.

### 3. Data Analysis

Analyzed sales performance across multiple dimensions:

- **Product Performance:** Top and bottom-performing products.
- **Sales Metrics:** Net Sales and Total Sales.
- **Profitability:** Profit contribution by product.
- **Quantity Analysis:** Units sold across different products.
- **Time-Based Analysis:** Sales trends and period comparisons.
- **Promotional Analysis:** Average discount by promotion category.
- **Geographical Analysis:** Sales and order distribution across cities.

### 4. Dashboard Development

Developed interactive Power BI report pages to present business performance from different perspectives.

The dashboard includes:

- Interactive date-range slicers.
- Customer, Product, and Promotion filters.
- Top and Bottom 5 product analysis.
- Sales trend visualizations.
- Profit vs. Net Sales scatter plot.
- Promotion-wise discount comparison.
- Period-based KPI comparison.
- Detailed transaction-level data table.

---

## Dashboard Analysis

### Page 1: Overview Data

This page provides a detailed view of the underlying sales transaction records.

It allows users to explore individual transactions using interactive filters.

**Key Attributes:**

| Category | Data Attributes |
|---|---|
| Order Information | Order ID |
| Customer Information | Customer ID, Customer Name |
| Product Information | Product ID, Product Name |
| Promotion Information | Promotion ID, Promotion Name |
| Transaction Details | Date |
| Discount Metrics | Discount Value, Discount Percentage |
| Sales Metrics | Net Sales, Price Per Unit |
| Profitability | Profit |
| Sales Volume | Total Sales, Units Sold |

**Business Purpose:**

- Examine individual sales transactions.
- Filter records by date, customer, product, and promotion.
- Understand transaction-level sales and profitability.
- Provide detailed information supporting the summarized dashboard analysis.

This page acts as the detailed data reference for exploring individual sales records.

---

### Page 2: Top/Bottom 5 Analysis

This page identifies the highest and lowest-performing products across three important business metrics:

- Net Sales
- Units Sold
- Profit

#### 1. Top 5 Products by Net Sales

| Product | Net Sales |
|---|---:|
| Apple iPhone 14 | 21.4M |
| Apple MacBook Air | 19.6M |
| Sony Bravia 55" TV | 19.4M |
| Samsung Galaxy S21 | 15.3M |
| HP Pavilion Laptop | 14.4M |

**Insight:**

- Apple iPhone 14 generates the highest net sales.
- Apple MacBook Air and Sony Bravia 55" TV are also major contributors.
- The top-performing products are dominated by electronics.

#### 2. Bottom 5 Products by Net Sales

| Product | Net Sales |
|---|---:|
| Tupperware Lunch Box | 259K |
| L'Oréal Shampoo | 168K |
| Nivea Body Lotion | 83K |
| Dove Soap Pack | 61K |
| Colgate Toothpaste | 21K |

**Insight:**

- Colgate Toothpaste has the lowest net sales among the displayed products.
- Personal care and household products dominate the bottom five.
- These products may require further investigation into pricing, demand, and sales strategies.

#### 3. Top 5 Products by Quantity

| Product | Units Sold |
|---|---:|
| Apple iPhone 14 | 281 |
| Raymond Suit | 274 |
| Fossil Smartwatch | 269 |
| Zara Casual Shirt | 269 |
| IFB Microwave Oven | 259 |

**Insight:**

Apple iPhone 14 leads in both net sales and quantity among the displayed top five products.

Other categories, including clothing, accessories, and home appliances, also demonstrate strong sales volume.

#### 4. Bottom 5 Products by Quantity

| Product | Units Sold |
|---|---:|
| Nivea Body Lotion | 219 |
| Tupperware Lunch Box | 215 |
| Milton Thermos Flask | 214 |
| Fabindia Kurta | 210 |
| Borosil Glass Set | 203 |

**Insight:**

Borosil Glass Set has the lowest sales quantity among the displayed products, followed by Fabindia Kurta.

#### 5. Top 5 Products by Profit

| Product | Profit |
|---|---:|
| Apple iPhone 14 | 2.14M |
| Apple MacBook Air | 1.96M |
| Sony Bravia 55" TV | 1.94M |
| Samsung Galaxy S21 | 1.53M |
| HP Pavilion Laptop | 1.44M |

**Insight:**

Apple iPhone 14 leads in profit contribution, followed by Apple MacBook Air and Sony Bravia 55" TV.

The same electronics products appear among the leading categories for both sales and profit.

#### 6. Bottom 5 Products by Profit

| Product | Profit |
|---|---:|
| Tupperware Lunch Box | 25.9K |
| L'Oréal Shampoo | 16.8K |
| Nivea Body Lotion | 8.3K |
| Dove Soap Pack | 8.1K |
| Colgate Toothpaste | 2.1K |

**Insight:**

Colgate Toothpaste contributes the lowest profit among the displayed products.

The comparison highlights products that may need further profitability analysis.

---

### Page 3: Sales by Period Comparison

This page compares sales performance across two independently selected date ranges.

The comparison focuses on three major business KPIs:

- Total Sales
- Total Profits
- Total Quantity

**Interactive Features:**

- Date Filter 1 for selecting the first comparison period.
- Date Filter 2 for selecting the second comparison period.
- Separate KPI cards for each selected period.

**Business Purpose:**

- Compare sales performance across different time periods.
- Evaluate changes in profitability.
- Understand differences in units sold.
- Support time-based business performance evaluation.

**Business Observation:**

The comparison page makes it easier to evaluate how sales, profits, and quantities differ between selected date ranges.

It can help stakeholders identify periods of stronger or weaker performance and investigate the factors contributing to those differences.

---

### Page 4: Sales Trends by Period

This page visualizes sales movement over time using a date-based trend chart.

The analysis covers the period from 2020 to 2024.

**Key Observations:**

- Sales fluctuate considerably across the selected period.
- Multiple sales peaks are visible across different dates.
- Some periods demonstrate significantly higher net sales than surrounding periods.
- Sales activity varies over time rather than following a consistently increasing pattern.

**Business Purpose:**

- Monitor sales fluctuations over time.
- Identify periods with unusually high sales.
- Understand changes in sales performance.
- Support time-based business planning and trend evaluation.

**Business Insight:**

The trend visualization highlights variations in sales performance across the reporting period.

Identifying high-performing and low-performing periods can help businesses investigate seasonal demand, promotional activities, and other factors influencing sales.

---

### Page 5: Relationship Between Profit & Net Sales and Average Discount by Promotion Categories

This page examines sales profitability and promotional discount patterns through two visualizations.

#### 1. Profit vs. Net Sales

A scatter plot is used to examine the relationship between profit and net sales.

**Observations:**

- The scatter plot displays a strong positive relationship between profit and net sales.
- Higher net sales values are generally associated with higher profit values.
- The visualization helps identify how profitability changes with increasing sales.

**Business Insight:**

Products and transactions generating higher net sales generally contribute higher profits in the displayed data.

However, businesses should also evaluate profit margins rather than relying only on total sales and profit values.

#### 2. Average Discount by Promotion Categories

This visualization compares discount values across different promotional categories.

The promotion categories displayed include:

| Promotion Category | Average Discount (Approx.) |
|---|---:|
| Weekend Flash Sale | 22.6K |
| Clearance Sale | 17.7K |
| Summer Sale | 7.4K |
| New Year Special | 3.2K |
| Festive Diwali | 0.3K |

**Observations:**

- Weekend Flash Sale has the highest displayed average discount value.
- Clearance Sale is the second-highest category.
- Festive Diwali has the lowest displayed value.

**Business Insight:**

Different promotional categories demonstrate different discount levels.

Comparing discounts with sales and profitability can help businesses evaluate promotional strategies and understand their financial impact.

---

### Page 6: Sales by Different Cities and Total Number of Orders

This page is listed in the report navigation and is intended to analyze geographical sales performance and order distribution.

The analysis focuses on:

- Sales contribution across different cities.
- Total number of orders.
- Geographical differences in business performance.

**Business Purpose:**

- Compare sales performance across cities.
- Identify locations contributing to overall sales.
- Understand geographical distribution of orders.
- Support location-based business decisions.

*Note: Detailed chart-level findings are not included because a screenshot of this page was not provided.*

---

## Overall Business Insights

Based on the available dashboard visualizations, the following observations were identified:

1. **Product Performance:** Apple iPhone 14 leads the displayed top-five products in both net sales and profit.

2. **Electronics Contribution:** Electronics products dominate the top-performing categories in terms of net sales and profitability.

3. **Low-Performing Products:** Colgate Toothpaste has the lowest displayed net sales and profit among the bottom-five products.

4. **Sales Volume:** Apple iPhone 14 also records the highest quantity among the displayed top-five products.

5. **Sales Fluctuations:** Sales demonstrate considerable variations between 2020 and 2024, highlighting the importance of monitoring time-based performance.

6. **Profitability Relationship:** The scatter plot indicates a positive relationship between net sales and profit.

7. **Promotional Discounts:** Weekend Flash Sale has the highest displayed discount value, while Festive Diwali has the lowest.

8. **Period Comparison:** Comparing sales, profit, and quantity across different date ranges provides a useful perspective on business performance over time.

---

## Conclusion

The Sales Analysis Power BI project transforms raw sales transaction data into an interactive business intelligence solution.

By combining product performance analysis, profitability evaluation, sales trends, promotional discount comparisons, and period-based analysis, the dashboard provides a comprehensive view of business performance.

The insights help identify high-performing products, recognize underperforming categories, understand sales fluctuations, and evaluate the relationship between sales and profitability.

The project demonstrates how interactive data visualization can support business monitoring, performance evaluation, and data-driven decision-making.

---


## Tools & Technologies Used

- **Power BI Desktop** – Dashboard development and interactive data visualization.
- **Power Query** – Data preparation and transformation.
- **DAX** – Measures and calculations for sales, profit, quantity, and business KPIs.
- **Data Analysis** – Product performance, profitability, and time-based analysis.
- **Data Visualization** – Bar Charts, Scatter Plots, KPI Cards, Line Charts, Tables, and Interactive Slicers.

---

## Author

**Khushi Baranwal**

- GitHub: [Khushi-git-ds](https://github.com/Khushi-git-ds)
- LinkedIn: [Khushi Baranwal](https://www.linkedin.com/in/khushi-baranwal-307014379/)
