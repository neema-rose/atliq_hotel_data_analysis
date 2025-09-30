# 🏨 AtliQ Hotels Data Analysis (EDA)

This project is part of the Gen AI & Data Science Bootcamp, focusing on **Exploratory Data Analysis (EDA)** of hotel booking data.  
The goal is to explore AtliQ Hotels' operational data, identify patterns, and prepare a clean dataset for future predictive modeling.

---

## 📑 Table of Contents
1. [Project Overview](#-project-overview)  
2. [Dataset Description](#-dataset-description)  
3. [Key Steps in the Analysis](#-key-steps-in-the-analysis)  
4. [Tools & Technologies](#-tools--technologies)  
5. [Major Insights](#-major-insights) 

---

## 📌 Project Overview
Hospitality is a data-driven industry where efficient use of bookings and revenue data is critical.  
This project explores AtliQ Hotels’ bookings to uncover insights on occupancy, revenue patterns, and data quality issues.

---

## 📂 Dataset Description
The analysis uses **5 CSV datasets**:
- `fact_bookings.csv` → Individual bookings  
- `fact_aggregated_bookings.csv` → Daily aggregated bookings per property  
- `dim_hotels.csv` → Hotel metadata (location, category)  
- `dim_rooms.csv` → Room category info  
- `dim_date.csv` → Calendar dimension  

---

## 🔑 Key Steps in the Analysis
1. **Data Import & Exploration**  
2. **Data Cleaning**  
   - Removed invalid guest counts  
   - Outlier analysis on revenue and ratings  
   - Null value assessment and imputation  
3. **Exploratory Visualizations**  
   - Booking platforms usage  
   - City-wise hotel distribution  
   - Revenue per room type  
4. **Business Insights**  
   - Identified demand > supply scenarios  
   - Verified high-revenue luxury room categories  
   - Highlighted missing data issues (ratings)  

---

## 🛠 Tools & Technologies
- Python (Pandas, NumPy)  
- Visualization (Matplotlib, Seaborn)  
- Jupyter Notebook  

---

## 📊 Major Insights

- **Booking Platforms**  
  Analysis revealed that a few platforms (e.g., MakeMyTrip, Goibibo) dominate overall bookings, while others contribute marginally. This highlights where AtliQ should focus digital marketing and partnerships.  

- **Capacity Shortages**  
  Multiple properties experienced days where successful bookings exceeded available capacity, indicating underestimation of demand or potential overbooking risks. Addressing this can improve customer satisfaction and revenue.  

- **Revenue by Room Category**  
  As expected, luxury categories like RT4 (Presidential Suites) generate significantly higher revenue compared to standard rooms. However, their occupancy is lower, suggesting a trade-off between pricing and utilization.  

- **City-Wise Bookings**  
  Distribution analysis shows that metropolitan cities (e.g., Mumbai, Bangalore) account for a large share of bookings, while smaller cities underperform. This insight could guide future property investments.  

- **Missing Ratings Data**  
  Around **58% of rating values were missing**, suggesting data collection or reporting gaps. Without reliable feedback, it’s difficult to evaluate customer satisfaction — a key area for data quality improvement.  

---

## 🧑‍💻 Skills Demonstrated
- Data wrangling (cleaning, handling nulls & outliers)  
- Exploratory visualization & insight communication  
- Business data interpretation in the hospitality domain  
- Portfolio-ready documentation  
---
