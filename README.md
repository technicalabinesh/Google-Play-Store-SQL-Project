# 📱 Google Play Store SQL Data Analysis Project

![MySQL](https://img.shields.io/badge/MySQL-8.0%2B-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Data Analytics](https://img.shields.io/badge/Focus-Exploratory_Data_Analysis-2EA44F?style=for-the-badge)
![License](https://img.shields.io/badge/License-Apache_2.0-blue?style=for-the-badge)

## 📌 Project Overview

The mobile app ecosystem is fiercely competitive, with millions of apps competing for user attention, downloads, and monetization across dozens of categories. This project performs an end-to-end **Exploratory Data Analysis (EDA)** and **business intelligence evaluation** on cleaned Google Play Store application data using **MySQL**.

By querying and aggregating app metadata—including categories, user ratings, review volumes, install tiers, pricing models, content ratings, and update frequencies—this analysis uncovers what separates high-performing, top-rated apps from the rest of the marketplace.

---

## 🎯 Business Objectives & Key Questions Answered

This SQL analysis is structured to answer core product, growth, and monetization questions:

1. **Market Saturation & Category Dominance:** Which app categories have the highest number of listed apps versus the highest total install volume?
2. **User Engagement & Ratings:** How do average user ratings and review counts vary across categories, and does a high volume of reviews correlate with higher ratings?
3. **Monetization Strategy (Free vs. Paid):** What proportion of the Play Store is free versus paid, and how do ratings, installs, and pricing tiers compare between monetization models?
4. **Top Performers & Outliers:** Which individual applications lead their respective categories in installs, user sentiment (ratings), and engagement?
5. **Audience & Content Segmentation:** How are apps distributed across age groups and content ratings (e.g., *Everyone*, *Teen*, *Mature 17+*), and which segments capture the largest user base?
6. **App Maintenance & Lifecycle:** How frequently are top-performing apps updated compared to lower-rated apps?

---

## 📂 Repository Structure

| File | Description |
| :--- | :--- |
| `googleplaystore_clean.csv` | Pre-processed and cleaned Google Play Store dataset ready for relational database ingestion (standardized numeric types for installs, size, price, and ratings). |
| `google_play_store_mysql_analysis.sql` | Complete MySQL script containing database/table setup, data validation checks, and structured analytical queries (aggregations, window functions, CTEs, and segmentation). |
| `LICENSE` | Apache-2.0 open-source license governing reuse and distribution. |
| `README.md` | Comprehensive project documentation, setup instructions, and analytical framework. |

---

## 🗄️ Dataset Schema & Attributes

The `googleplaystore_clean.csv` dataset includes structured attributes describing each mobile application:

- **`App`**: Name of the mobile application
- **`Category`**: Primary Play Store category (e.g., *Family*, *Game*, *Tools*, *Business*, *Productivity*)
- **`Rating`**: Average user rating (scale of 1.0 to 5.0)
- **`Reviews`**: Total number of user reviews submitted
- **`Size`**: Application file size (standardized numeric format)
- **`Installs`**: Cumulative install count / milestone tier
- **`Type`**: Monetization model (`Free` or `Paid`)
- **`Price`**: Retail price in USD (`0` for free apps)
- **`Content_Rating`**: Target age group classification (*Everyone*, *Teen*, *Everyone 10+*, *Mature 17+*)
- **`Genres`**: Specific sub-genre classification
- **`Last_Updated`**: Date of the most recent app version release
- **`Current_Ver`**: Current software version number
- **`Android_Ver`**: Minimum required Android OS version

---

## 🛠️ SQL Techniques & Analytical Methods Demonstrated

The queries inside `google_play_store_mysql_analysis.sql` showcase practical SQL workflows used in Data Analyst and BI roles:

- **Data Profiling & Quality Checks:** Null/missing value audits, duplicate app detection, and distribution summaries.
- **Aggregations & Grouping:** Multi-dimensional summaries using `GROUP BY`, `HAVING`, `COUNT()`, `SUM()`, `AVG()`, `MIN()`, and `MAX()`.
- **Conditional Logic & Segmentation:** Custom bucketing for rating tiers, install brackets, and price ranges using `CASE WHEN`.
- **Window Functions & Rankings:** Identifying top-N apps per category using `ROW_NUMBER()`, `RANK()`, and `DENSE_RANK()` partitioned by category.
- **Common Table Expressions (CTEs) & Subqueries:** Modularizing multi-step calculations such as category market share percentages and rating-to-review ratios.

---

## 🚀 How to Reproduce This Project Locally

### Prerequisites
- **MySQL Server 8.0+** (or MariaDB equivalent)
- **MySQL Workbench**, DBeaver, or MySQL Command-Line Client

### Step-by-Step Setup

1. **Clone the repository**
   ```bash
   git clone [https://github.com/technicalabinesh/Google-Play-Store-SQL-Project.git](https://github.com/technicalabinesh/Google-Play-Store-SQL-Project.git)
   cd Google-Play-Store-SQL-Project
