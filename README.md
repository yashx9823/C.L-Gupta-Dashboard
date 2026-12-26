# E-Commerce Sales Performance Dashboard (2025–2026)

An end-to-end data analytics project built for **C. L. Gupta Exports Ltd. (Moradabad)** using **Excel**, **MySQL**, and **Power BI** to analyze e-commerce sales, regional performance, payment trends, and order returns across 250 transactions.

---

## Project Overview
* **Dataset:** 250 orders | 22 columns (2025–2026)
* **Tools Used:** Microsoft Excel, MySQL Workbench, Power BI Desktop (DAX & Power Query)
* **Workflow:** Raw Data → Excel Cleaning & Analysis → SQL Querying → Power BI Interactive Dashboard

---

## Key KPIs
* **Total Revenue:** ₹5,24,187.30
* **Total Orders:** 250
* **Delivered Revenue:** ₹4,11,527.90 (190 orders | 76.0%)
* **Cancelled & Returned Loss:** ₹73,406.30 (44 orders | 17.6%)
* **Average Order Value (AOV):** ₹2,096.75

---

## Key Insights
* **Regional Performance:** **Agra** led all cities with ₹2,52,017.95 in revenue, while **Mainpuri** had the lowest (₹2,653.15). At the state level, **Uttar Pradesh** topped sales (₹4,43,279.65) and **Madhya Pradesh** had the lowest (₹25,029.35).
* **Category Performance:** **Electronics** generated the highest revenue (₹1,92,769.15), followed by **Fashion** (₹1,52,067.90). **Groceries & Local Specialty** recorded the lowest (₹40,039.75).
* **Sales Trend:** Sales grew in **2026** (₹3,16,850.45) compared to **2025** (₹2,07,336.85). **August** was the peak month (₹76,134.05), while **January** saw the lowest sales (₹27,154.15).
* **Customer Demographics:** **Male** customers contributed ₹3,06,282.50 compared to **Female** customers at ₹2,17,904.80.
* **Payment Preferences:** **UPI** was the most preferred payment method (37.42% | ₹1,96,144.80), followed by **Cash on Delivery** (25.14% | ₹1,31,792.70). **Net Banking** had the lowest share (5.46% | ₹28,615.20).
* **Returns & Cancellations:** Cancelled orders totaled ₹37,925.25 (24 orders) and Returned orders totaled ₹35,481.05 (20 orders).

---

## Repository Structure
* `ecommerce_agra_region_250rows.csv` — Raw e-commerce dataset
* `ecommerce_analysis.xlsx` — Excel tables, Pivot Tables, and exploratory analysis
* `ecommerce_queries.sql` — MySQL queries for revenue, city, category, and return analysis
* `CL_Gupta_Exports_Dashboard.pbix` — Interactive Power BI dashboard file
* `dashboard_preview.png` — Screenshot of the final Power BI dashboard

---

## How to Use
1. Download or clone the repository.
2. Open the `.pbix` file in **Power BI Desktop** to explore interactive slicers (`Year`, `City/Region`, `Product Category`, `Order Status`, `Payment Method`).
3. Run the `.sql` file in **MySQL Workbench** after importing the CSV into a table named `ecommerce_orders`.
