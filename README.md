# 📊 Customer Shopping Behavior Analysis using using Python, PostgreSQL and Power BI

<div align="center">

### End-to-End Data Analytics Project using Python, PostgreSQL & Power BI

Transforming raw customer transaction data into actionable business insights through data cleaning, SQL analytics, and interactive dashboards.

</div>

---

# 📌 Table of Contents

- [Overview](#-overview)
- [Business Problem](#-business-problem)
- [Project Objectives](#-project-objectives)
- [Dataset Information](#-dataset-information)
- [Technology Stack](#-technology-stack)
- [Project Workflow](#-project-workflow)
- [Data Preprocessing](#-data-preprocessing)
- [SQL Business Analysis](#-sql-business-analysis)
- [Power BI Dashboard](#-power-bi-dashboard)
- [Key Insights](#-key-insights)
- [Business Recommendations](#-business-recommendations)
- [Project Structure](#-project-structure)
- [How to Run](#-how-to-run)
- [Skills Demonstrated](#-skills-demonstrated)
- [Future Improvements](#-future-improvements)
- [Contact](#-contact)

---

# 📖 Overview

This project analyzes customer shopping behavior using Python, PostgreSQL, SQL, and Power BI to uncover valuable business insights from retail transaction data.

The complete analytics workflow includes:

- Data Cleaning & Transformation
- Feature Engineering
- PostgreSQL Database Integration
- SQL Business Analysis
- Interactive Dashboard Development
- Business Insight Generation

The project demonstrates an end-to-end data analytics pipeline similar to those used by Data Analysts in industry.

---

# 🎯 Business Problem

Retail businesses generate thousands of customer transactions every day.

Without proper analysis, it becomes difficult to answer important business questions such as:

- Which products generate the highest revenue?
- Who are the most valuable customers?
- Which age groups spend the most?
- Do discounts actually increase sales?
- How effective are subscriptions?
- Which products perform best in each category?

This project answers these questions using SQL and Power BI.

---

# 🎯 Project Objectives

- Analyze customer purchasing behavior
- Discover revenue trends
- Segment customers based on purchasing history
- Evaluate subscription performance
- Compare shipping methods
- Analyze product performance
- Build an interactive dashboard for business users

---

# 📂 Dataset Information

| Feature | Value |
|---------|------:|
| Records | 3,900 |
| Columns | 18 |
| Missing Values | 37 |

### Dataset Features

- Customer ID
- Age
- Gender
- Location
- Category
- Item Purchased
- Purchase Amount
- Review Rating
- Subscription Status
- Shipping Type
- Discount Applied
- Promo Code Used
- Previous Purchases
- Purchase Frequency
- Payment Method
- Season
- Color
- Size

---

# 🛠 Technology Stack

| Tool | Purpose |
|------|----------|
| Python | Data Cleaning |
| Pandas | Data Manipulation |
| NumPy | Numerical Analysis |
| PostgreSQL | Database |
| SQLAlchemy | Database Integration |
| SQL | Business Analysis |
| Power BI | Dashboard & Visualization |

---

# 🔄 Project Workflow

```
Raw Dataset
      │
      ▼
Data Cleaning (Python)
      │
      ▼
Feature Engineering
      │
      ▼
PostgreSQL Database
      │
      ▼
SQL Business Analysis
      │
      ▼
Power BI Dashboard
      │
      ▼
Business Insights
```

---

# 🧹 Data Preprocessing

The dataset was cleaned and prepared using Python.

### Steps Performed

✔ Checked data quality

✔ Performed Exploratory Data Analysis

✔ Handled missing values

✔ Standardized column names

✔ Created new features

✔ Removed redundant columns

✔ Loaded cleaned dataset into PostgreSQL

### Feature Engineering

Created additional business features:

- Age Group
- Purchase Frequency (Days)

---

# 🗄 SQL Business Analysis

Advanced SQL queries were written to answer real-world business questions.

### Business Problems Solved

- Revenue Analysis by Gender
- Top Rated Products
- High Spending Customers
- Customer Segmentation
- Shipping Performance
- Subscription Analysis
- Discount Dependency
- Top Products by Category
- Revenue by Age Group
- Repeat Buyer Analysis

### SQL Concepts Used

- Common Table Expressions (CTEs)
- Window Functions
- CASE Statements
- Aggregate Functions
- GROUP BY
- HAVING
- Subqueries
- Ranking Functions

---

# 📊 Power BI Dashboard

The interactive dashboard provides business users with valuable insights through dynamic visualizations.

### Dashboard Features

- KPI Cards
- Revenue Analysis
- Customer Count
- Average Purchase Amount
- Review Rating
- Sales by Category
- Revenue by Category
- Revenue by Age Group
- Subscription Distribution
- Interactive Filters
- Dynamic Slicers

---

# 📸 Dashboard Preview

<img width="1201" height="657" alt="Screenshot 2026-08-08 020248" src="https://github.com/user-attachments/assets/a25f33aa-5d17-473c-8819-24b1b0251bcb" />

<p align="center">
<img src="Dashboard/dashboard.png" width="900">
</p>

---

# 💡 Key Insights

- Clothing generated the highest overall revenue.
- Loyal customers represented the largest customer segment.
- Young Adults contributed the highest revenue.
- Express Shipping customers spent slightly more on average.
- Certain products showed high dependence on discounts.
- Subscription adoption has room for improvement.

---

# 📈 Business Recommendations

- Introduce attractive subscription benefits.
- Launch loyalty programs for repeat customers.
- Optimize discount strategies.
- Focus marketing on high-performing products.
- Personalize customer promotions.
- Improve customer retention strategies.

---

# 📁 Project Structure

```
Customer_Shopping_Behavior_Analysis/
│
├── Dataset/
│   └── customer_shopping_behavior.csv
│
├── Python/
│   ├── customer_shopping_behavior_analysis.ipynb
│
├── SQL/
│   └── customer_behavior_analysis_PostgreSQL.sql
│
├── Dashboard/
│   ├── customer_behavior_analysis_dashboard.pbix
│
├── Report/
│   └── customer_behavior_analysis_report.pdf
│
├── requirements.txt
│
├── LICENSE
│
└── README.md
```

---

# ▶️ How to Run

### Clone Repository

```bash
git clone https://github.com/mshahfaisal47-bot/customer-shopping-behavior-analysis.git
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Data Handling python file

```bash
customer_shopping_behavior_analysis.ipynb
```

### Execute SQL Queries

Run the SQL scripts inside PostgreSQL.

### Open Dashboard

Open the `.pbix` file in Power BI Desktop.

---

# 🏆 Skills Demonstrated

### Data Analysis

- Data Cleaning
- Exploratory Data Analysis
- Feature Engineering
- Business Analysis

### SQL

- Advanced SQL
- CTEs
- Window Functions
- Aggregation
- Ranking
- Customer Segmentation

### Database

- PostgreSQL
- SQLAlchemy

### Business Intelligence

- Power BI
- Dashboard Design
- KPI Reporting
- Data Visualization
- Data Storytelling

---

# 🚀 Future Improvements

- Customer Lifetime Value (CLV)
- Sales Forecasting
- Machine Learning Prediction
- Real-Time Dashboard
- Power BI Service Deployment
- Streamlit Web Application

---

# 📄 License

This project is licensed under the **MIT License**.

---

# 👨‍💻 Author

## Md Shah Faisal

🎓 B.Tech in Computer Science & Engineering

📧 Email: mshahfaisal0@gmail.com

💼 LinkedIn: https://www.linkedin.com/in/md-shah-faisal-28a654212

🌐 GitHub: https://github.com/mshahfaisal47-bot

---

<div align="center">

### ⭐ If you found this project helpful, consider giving it a Star!

</div>
