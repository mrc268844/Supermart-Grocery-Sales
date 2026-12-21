# Supermart-Grocery-Sales-Dashboard #
**Student:** Rahul Meena | **Tool used:** Microsoft Excel
## 1. Project overview
This project focuses on analyzing Supermart grocery sales data to understand overall business performance, product performance, profitability, discount impact, and geographical sales distribution.
An interactive dashboard was developed using Microsoft Excel to help management identify top-performing product categories, profitable regions, sales trends, and areas where sales are high but profit is comparatively low.
## 2. Dataset 
- Total Records (Rows): 9,994
- Total Columns: 15
- Date Range: 03 January 2015 to 30 December 2018
- Total Categories: 7
- Total Sub-Categories: 23
- Total Cities: 24
- Total Regions: 5
- Total States: 1 (Tamil Nadu)
**They Ask for**
- Order ID
- Customer Name
- Category
- Sub Category
- City
- Order Date
- Region
- Sales
- Discount
- Profit
- State
- Year
- Profit Margin
# Main Areas of Analysis:
- Overall sales and profit performance.
- Category-wise and sub-category-wise sales.
- Year-wise sales trends.
- Region-wise sales and profit.
- Relationship between discount and profit.
- State-wise and city-wise sales.
- Identification of high-sales and comparatively low-profit locations.
## 3. Data Preparation
*Checks done:*
Missing Values: No missing values were found in the 9,994 records.
- Duplicate Records: No exact duplicate rows were found.
- Order IDs: All 9,994 Order IDs are unique.
- Data Types: The Order Date field is stored in date format, while Sales and Profit are numerical fields.
- Year: The year information was checked against the Order Date field.
*Fields Used in Analysis:*
- Year: Used for analyzing yearly sales performance.
- Profit Margin: Used to compare profitability across categories and cities. 
- Discount: Used to study its relationship with profit.
- Sales and Profit: Used for business performance analysis.
*Cancelled and Returned Orders:*
The provided dataset does not contain separate order-status, cancellation-status, or return-status fields. Therefore, cancellation and return rates cannot be calculated from the available data.
## 4. KPI Definitions
The dashboard contains four major Key Performance Indicators (KPIs).
1. Total Sales  , Formula: Total Sales = SUM(Sales) , Result: ₹1,49,56,982 (approximately ₹1.50 Cr)
2. Total Profit  , Formula: Total Profit = SUM(Profit) ,Result: ₹37,47,121.20 (approximately ₹0.37 Cr)
3. Profit Margin (%), Formula: Profit Margin (%) = (Total Profit / Total Sales) × 100 , Result: 25.05%
4. Return Rate (%)  ,formula : Return Rate (%) = (Returned Order / Total Order )×100 

## 5. Dashboard Preview
- The dashboard provides a visual representation of sales, profit, product categories, yearly performance, geographical performance, and discount analysis.
- It includes KPI cards and charts to make business performance easier to understand.
## 6. Key Findings
*1. Overall Business Performance*
The business generated total sales of ₹1.50 Cr and total profit of approximately ₹0.37 Cr, with an overall profit margin of 25.05%.
*2. Category-Wise Sales Performance*
Eggs, Meat & Fish is the highest-selling category, generating ₹22,67,401 in total sales.
*3. Sub-Category Performance*
Health Drinks is the highest-selling sub-category, contributing ₹10,51,439 in sales.
*4. Profit Performance*
Snacks generates the highest category-wise profit of ₹5,68,178.85, followed closely by Eggs, Meat & Fish at ₹5,67,357.22.
*5. Year-Wise Sales Performance*
Sales increased from ₹29,75,599 in 2015 to ₹49,77,512 in 2018, showing an overall upward trend.
*6. Region-Wise Performance*
he West region contributes the highest sales of ₹47,98,743 and the highest profit of ₹11,92,004.61.

## 7. Recommendations
1. Focus on High-Performing Categories
The business should continue strengthening the Snacks and Eggs, Meat & Fish categories because they contribute the highest sales and profit, respectively.
2. Improve Profitability in Lower-Margin Cities
Management should review pricing, discounts, and operating costs in cities such as Tenkasi, Namakkal, and Kanyakumari, which have comparatively lower profit margins.
3. Strengthen Regional Sales Strategies
The West region should be studied to identify successful business practices that could be applied to other regions.
4. Monitor Discount Policies
Management should regularly evaluate discount strategies and their impact on profitability rather than assuming that higher discounts will increase profit.
5. Promote High-Selling Sub-Categories
Health Drinks should receive attention in inventory planning and sales strategies because it generates the highest sub-category sales.
## 8. How to Use the Dashboard
*Users can explore:*
- KPI Cards: View total sales, total profit, profit margin, and total orders.
- Category-Wise Sales: Compare sales across different product categories.
- Year-Wise Sales: Understand changes in sales over time.
- Region-Wise Sales: Compare the performance of different regions.
- Category and Sub-Category Analysis: Identify the highest-selling products and categories.
- Profit Analysis: Compare profit across categories and regions.
- Discount Analysis: Examine the relationship between discount and profit.
- City and State Analysis: Understand geographical sales distribution.
## 9. Limitations
- Only Tamil Nadu is represented in the state field, so comparisons between different states are not possible.
- he current dashboard displays yearly sales trends rather than monthly sales trends.
- Return and cancellation rates cannot be calculated because the dataset does not contain order-status information.
- Payment method and order fulfilment analysis are not included because the required fields are unavailable.
- The dataset covers the period from January 2015 to December 2018 and does not represent more recent sales activity.

