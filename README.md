# -Retail-Sales-Data-Analysis-Project-
🎯 Project Overview This project aims to explore, clean, and analyze sales data from a retail store using Microsoft Excel. The objective is to identify buyer behaviors, evaluate the performance of different product 
categories, and provide data-driven recommendations to boost sales and optimize marketing strategies.

💾 Data Source
The analysis is based on a real, open-source dataset from Kaggle:
Source: [Kaggle - Retail Sales Dataset by Linda Cheruto]
https://www.kaggle.com/datasets/terencekatua/retail-sales-dataset

---

📈 Key Insights
After cleaning the data and utilizing Pivot Tables, the following insights were extracted:

Total Revenue: 
The store generated a total revenue of 131,870 SAR across 200 successful transactions.

Product Category Performance:
Electronics: This is the primary revenue driver for the store, generating 108,200 SAR on its own (accounting for approximately 82% of total sales).
Clothing: Generated a total of 15,015 SAR in sales.
Beauty: Generated a total of 8,655 SAR in sales.

Gender Buying Behavior:
Male Customers: They are the dominant buyers in the Electronics category, contributing 67,500 SAR (62% of the category's total sales).
Female Customers: They show stronger purchasing power in the Clothing category, with sales reaching 8,560 SAR compared to males (6,455 SAR).

---


📂 Step 1: Data Cleaning & Total Revenue Calculation
Action: I calculated the overall total sales by applying the =SUM(I2:I201) formula to the Total Amount column.
Purpose: To determine the store's complete gross revenue across all recorded transactions and ensure there were no missing or broken values in the calculation range.


<img width="1920" height="1080" alt="Desktop Screenshot 2026 07 15 - 18 19 52 17" src="https://github.com/user-attachments/assets/763d296a-cdf0-4087-a57c-2e10a7196b63" />








📊 Step 2: Multi-Dimensional Analysis Using Pivot Tables
Action: I created a Pivot Table to cross-analyze and aggregate the data by placing Product Category in the Rows, Gender in the Columns, and summing up the Total Amount in the Values area.
Purpose: To break down the total sales across different departments and identify which gender group (Male vs. Female) represents the dominant customer segment for each product category.


<img width="1920" height="1080" alt="Desktop Screenshot 2026 07 15 - 18 32 24 21" src="https://github.com/user-attachments/assets/16b1de8e-1e93-4d00-9c40-a95553caa336" />




📈 Step 3: Data Visualization for Easy Reading
Action: I generated a clustered column chart (labeled as "GENDER BUY") to visually represent the sales of each product category split by gender.
Purpose: To transform complex numbers into a clean, easy-to-read visual format, allowing stakeholders to instantly grasp which gender group purchased the most in each category.


<img width="1920" height="1080" alt="Desktop Screenshot 2026 07 15 - 18 36 32 08" src="https://github.com/user-attachments/assets/d760298a-a433-4c43-8383-51dbe2b1715f" />








💡 Business Recommendations
Based on the findings, the following recommendations are proposed for the executive management and marketing teams:

Targeted Advertising for Electronics: Direct sponsored ad campaigns for electronic products specifically toward men to maximize the Return on Ad Spend (ROAS).
Boost Clothing Sales for Women: Launch tailored promotional offers for women (e.g., "Buy 1 Get 1 Free") to increase the sales share of the clothing category and drive more engagement.
Re-evaluate the Beauty Category: Conduct a review to understand the low performance of the beauty section (only 8,655 SAR) and determine whether it requires product diversification or price adjustments to attract more shoppers.

by abdullah baroom



