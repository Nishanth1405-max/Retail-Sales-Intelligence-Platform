# 🛍️ Retail Sales Intelligence Platform

<div align="center">

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.x-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![PowerBI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

**An end-to-end retail customer behavior analytics project — from raw CSV to actionable business strategy.**

*Data Cleaning · Feature Engineering · EDA · SQL Analysis · Power BI Dashboard · Consulting Report*

</div>

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Business Problem](#-business-problem)
- [Objectives](#-objectives)
- [Dataset Description](#-dataset-description)
- [Project Architecture](#-project-architecture)
- [Workflow Diagram](#-workflow-diagram)
- [Technologies Used](#-technologies-used)
- [Feature Engineering](#-feature-engineering)
- [EDA Summary](#-eda-summary)
- [Key Business Insights](#-key-business-insights)
- [Folder Structure](#-folder-structure)
- [How to Install & Run](#-how-to-install--run)
- [Future Improvements](#-future-improvements)
- [Learning Outcomes](#-learning-outcomes)
- [Author](#-author)

---

## 📌 Project Overview

This project simulates the analytical workflow a **Data Analyst** would deliver to a retail business
stakeholder — starting from a raw transactional CSV file and ending with a complete suite of
deliverables: a cleaned and feature-engineered dataset, 20+ exploratory visualizations, SQL business
queries, an interactive Power BI dashboard, and a consulting-style written report.

The dataset contains **3,900 customer transactions** across clothing, footwear, outerwear, and
accessories categories, covering demographics, purchase behavior, product preferences, shipping
choices, payment methods, discount usage, and customer satisfaction ratings.

---

## 🎯 Business Problem

A mid-sized multi-category retailer wants to better understand:

- **Who** its most valuable customers are (demographics, segments)
- **What** drives their purchasing behavior (category, season, discount sensitivity)
- **Where** regional revenue is concentrated (state-level analysis)
- **How** subscription status and loyalty correlate with revenue
- **Why** some customers leave lower review ratings than others (quality gaps)

Without these answers, marketing budgets, inventory plans, and retention programs are based on
intuition rather than evidence.

---

## 🎯 Objectives

| # | Objective |
|---|-----------|
| 1 | Clean and structure raw transactional data for analysis |
| 2 | Engineer new features to enable deeper customer segmentation |
| 3 | Perform comprehensive EDA to uncover behavioral patterns |
| 4 | Translate findings into clear, business-relevant insights |
| 5 | Deliver SQL queries for ongoing reporting via relational database |
| 6 | Summarize findings in a consulting-style report for non-technical stakeholders |

---

## 🗂️ Dataset Description

| Attribute | Detail |
|-----------|--------|
| **File** | `data/customer_shopping_behavior.csv` |
| **Records** | 3,900 customer transactions |
| **Original columns** | 18 |
| **After cleaning** | 17 (1 redundant column removed) |
| **Engineered features** | 2 new columns added |
| **Domain** | Retail / E-commerce |

**Column Summary:**

| Column | Type | Description |
|--------|------|-------------|
| `customer_id` | int | Unique customer identifier |
| `age` | int | Customer age in years |
| `gender` | str | Customer gender |
| `item_purchased` | str | Name of purchased item |
| `category` | str | Product category |
| `purchase_amount` | int | Transaction value (USD) |
| `location` | str | U.S. state of purchase |
| `season` | str | Season of purchase |
| `review_rating` | float | Customer review score (1–5) |
| `subscription_status` | str | Whether customer has a subscription |
| `shipping_type` | str | Shipping method selected |
| `discount_applied` | str | Whether a discount was applied |
| `previous_purchases` | int | Number of prior transactions |
| `payment_method` | str | Payment method used |
| `frequency_of_purchases` | str | Self-reported purchase frequency |
| `age_group` *(engineered)* | category | Quartile-based age segment |
| `purchase_frequency_days` *(engineered)* | int | Estimated days between purchases |

---

## 🏗️ Project Architecture

```
Retail-Sales-Intelligence-Platform/
├── notebooks/        → Core Jupyter analysis notebook
├── data/             → Raw source dataset
├── sql/              → 13 business SQL queries + reusable view
├── dashboard/        → Power BI interactive dashboard
├── reports/          → Consulting-style written report
├── presentation/     → Executive slide deck
├── images/           → Exported chart images
└── docs/             → Supporting documents
```

---

## 🔄 Workflow Diagram

```
┌──────────────────────────────────────────┐
│          RAW DATA INGESTION              │
│   customer_shopping_behavior.csv         │
│           3,900 rows, 18 cols            │
└──────────────────┬───────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────┐
│          DATA UNDERSTANDING              │
│  shape · dtypes · missing values · stats │
└──────────────────┬───────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────┐
│            DATA CLEANING                 │
│  median imputation · snake_case rename   │
│  redundant column removal                │
└──────────────────┬───────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────┐
│         FEATURE ENGINEERING              │
│  age_group · purchase_frequency_days     │
└──────────────────┬───────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────┐
│       EXPLORATORY DATA ANALYSIS          │
│  20+ charts · business interpretations   │
└─────────────┬────────────────────────────┘
              │
       ┌──────┴──────┐
       ▼             ▼
  SQL Export      Reporting
  PostgreSQL      Power BI
  MySQL           Consulting Report
  SQL Server      Presentation
```

---

## 🛠️ Technologies Used

| Tool / Library | Purpose |
|----------------|---------|
| **Python 3.11+** | Core analysis language |
| **pandas** | Data wrangling and transformation |
| **NumPy** | Numerical operations |
| **Matplotlib** | Base plotting engine |
| **Seaborn** | Statistical visualizations |
| **SQLAlchemy** | Database ORM and export |
| **psycopg2 / pymysql / pyodbc** | Database connectors |
| **Jupyter Notebook** | Interactive analysis environment |
| **PostgreSQL** | Primary SQL target |
| **Power BI Desktop** | Interactive business dashboard |

---

## 🛠️ Feature Engineering

### `age_group`
Splits customers into four equal-sized quartile-based segments using `pd.qcut()`:

| Segment | Description |
|---------|-------------|
| Young Adult | Youngest quartile |
| Adult | Second quartile |
| Middle-aged | Third quartile |
| Senior | Oldest quartile |

Using quartiles ensures each segment has an equal number of customers, making comparisons of
*spending behavior* (rather than population size) between groups statistically fair.

### `purchase_frequency_days`
Maps the categorical frequency label to an estimated number of days between purchases:

| Label | Days |
|-------|------|
| Weekly | 7 |
| Fortnightly / Bi-Weekly | 14 |
| Monthly | 30 |
| Quarterly / Every 3 Months | 90 |
| Annually | 365 |

---

## 📊 EDA Summary

| Theme | Charts |
|-------|--------|
| Demographics | Age, Gender, Age group distributions |
| Revenue | Purchase amount, Revenue by category/season/location, Top 10 states |
| Behavior | Subscription, Discount usage, Purchase frequency, Payment method |
| Product | Category sales, Shipping type, Category × Season heatmap |
| Satisfaction | Review rating distribution, Review rating by category |
| Correlations | Heatmap, Pairplot, Boxplots by age group and gender |

---

## 💡 Key Business Insights

1. **Clothing is the revenue engine** — leads in both transaction volume and total revenue.
2. **Geographic concentration** — top states represent a disproportionate share of revenue.
3. **Subscription gap** — majority of customers are unsubscribed; large loyalty opportunity.
4. **Discount ubiquity** — significant share of transactions involve a discount; promo codes are the sole mechanism.
5. **Spend is not demographic-driven** — behavioral segmentation outperforms demographic targeting.
6. **Moderate satisfaction** — ratings cluster in the middle range; room to improve.
7. **Seasonal-category demand patterns** — Category × Season heatmap informs inventory and promotions timing.

---

## 📁 Folder Structure

```
Retail-Sales-Intelligence-Platform/
├── data/
│   └── customer_shopping_behavior.csv
├── notebooks/
│   └── 01_Retail_Sales_Analysis.ipynb
├── sql/
│   └── retail_business_queries.sql
├── dashboard/
│   └── Retail_Sales_Dashboard.pbix
├── reports/
│   └── Retail_Sales_Intelligence_Report.md
├── presentation/
│   └── Customer-Shopping-Behavior-Analysis.pptx
├── images/
├── docs/
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

---

## 🚀 How to Install & Run

### 1. Clone the repository
```bash
git clone https://github.com/Nishanth1405-max/Retail-Sales-Intelligence-Platform.git
cd Retail-Sales-Intelligence-Platform
```

### 2. Create and activate a virtual environment
```bash
python -m venv venv
source venv/bin/activate       # macOS/Linux
venv\Scripts\activate          # Windows
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook
```bash
jupyter notebook notebooks/01_Retail_Sales_Analysis.ipynb
```

### 5. (Optional) SQL Export
Run the SQL Export section in the notebook to load the cleaned DataFrame into your database,
then open `sql/retail_business_queries.sql` in pgAdmin, DBeaver, or any SQL client.

### 6. (Optional) Power BI Dashboard
Open `dashboard/Retail_Sales_Dashboard.pbix` in **Power BI Desktop**.

---

## 🔮 Future Improvements

| Improvement | Description |
|-------------|-------------|
| CLV Modeling | Predict customer lifetime value per segment |
| Churn Prediction | Identify at-risk customers using purchase frequency |
| Market Basket Analysis | Association rules for co-purchased items |
| Streamlit Dashboard | Python-native interactive dashboard |
| Time-Series Analysis | Add dates and model seasonal trends |
| A/B Test Simulation | Simulate discount vs. no-discount group outcomes |

---

## 🎓 Learning Outcomes

- ✅ **Pandas** — end-to-end data cleaning, transformation, and aggregation
- ✅ **NumPy** — numerical and array-level operations
- ✅ **Matplotlib & Seaborn** — publication-quality, consistently styled visualizations
- ✅ **Feature Engineering** — creating analytically meaningful columns from raw fields
- ✅ **Business Analysis** — translating statistics into stakeholder-ready recommendations
- ✅ **SQL** — CTEs, window functions, views, aggregation, ranking, filtering
- ✅ **SQLAlchemy** — DataFrame export to PostgreSQL, MySQL, and SQL Server
- ✅ **Project Documentation** — professional GitHub portfolio presentation

---

## 👤 Author

**Nishanth Popuri**
📧 [nishanthpopuri@gmail.com](mailto:nishanthpopuri@gmail.com)
🔗 [linkedin.com/in/nishanth-popuri-9085bb329](https://www.linkedin.com/in/nishanth-popuri-9085bb329/)
🐙 [github.com/Nishanth1405-max](https://github.com/Nishanth1405-max)
---

## 📜 License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

---

<div align="center">

<br>
<hr width="50%">
<br>

# 🚀 Thank You for Visiting!

<i>"Transforming raw data into actionable insights through analytics and visualization."</i>

<br>

⭐ If this project helped you learn something new or inspired your own work, please consider giving it a star.

<br>

**Happy Learning • Happy Coding • Keep Building 📊**

<br>

Made with ❤️ by <b>Nishanth Popuri</b>

</div>