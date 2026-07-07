Headline - **Superstore Executive Summary** 📊

## 📝 Project Overview
This project is a comprehensive data visualization dashboard created as part of the **CodeAlpha Data Analytics Internship** (Task 3: Data Visualization). The goal of this project is to transform raw retail data into an interactive, minimalist Power BI dashboard that provides high-level executive insights into sales performance, profitability, and regional trends.

## 🛠️ Applications & Tools Used
* **Microsoft Excel:** Data cleaning, type formatting, and feature engineering.
* **Microsoft Power BI:** Data modeling, DAX measure creation, and interactive data visualization.
* **Kaggle:** Source of the raw dataset.

## 📂 Dataset
* **Source:** Global Superstore Dataset (Kaggle)
* **Details:** 9,994 rows of retail transaction data including metrics like Order Date, Ship Date, Sales, Profit, Category, and Region.

## 👣 Step-by-Step Implementation Process

### Step 1: Data Cleaning & Preprocessing (Excel)
* **Format Conversion:** Converted raw `.csv` data into structured Excel Tables (`.xlsx`) to enable dynamic ranges.
* **Data Type Standardization:** Resolved international date formatting errors (US vs. Standard) using the "Text to Columns" function to ensure uniform date hierarchies.
* **Feature Engineering:** 
  * Created a `Delivery Day` column by calculating the mathematical difference between Ship Date and Order Date.
  * Created a `Profit Margin` column for row-level financial analysis.
* **Quality Assurance:** Checked for missing values, blank rows, and removed potential duplicates.

### Step 2: Exploratory Data Analysis (EDA)
Formulated core business questions to guide the dashboard design:
1. What are the high-level financial KPIs (Sales, Profit, Margin)?
2. Which specific sub-categories drive the most profit (and which are losing money)?
3. How do sales trend across different financial quarters and months?
4. What is the geographical distribution of sales across the country?

### Step 3: Data Modeling & DAX (Power BI)
Imported the cleaned Excel file into Power BI and created dynamic DAX measures for the executive KPIs:
* `Total Sales = SUM('Table1'[Sales])`
* `Total Profit = SUM('Table1'[Profit])`
* `Profit Margin = DIVIDE([Total Profit], [Total Sales], 0)`

### Step 4: Data Visualization & Dashboarding
Designed a minimalist, monochromatic dashboard focusing on data storytelling rather than visual clutter. 
* **KPI Cards:** Placed at the top for immediate executive visibility.
* **Line Chart:** Displaying monthly/quarterly sales trends over time.
* **Grayscale Map:** Visualizing total sales by state using bubble sizes.
* **Horizontal Bar Chart:** Ranking product sub-categories by overall profitability.
* **Slicers:** Added dynamic regional filtering for interactive analysis.
* **Branding:** Integrated custom *Avisek Captures* watermark for portfolio personalization.

---
**Author:** Avisek Mallick
*Intern, CodeAlpha*

```
