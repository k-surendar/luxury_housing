# 🏡 Luxury Housing Sales Analysis – Bengaluru

## 📌 Project Overview

This project focuses on analyzing luxury housing sales data in Bengaluru using an end-to-end data analytics pipeline. The workflow includes data cleaning and preprocessing using Python, loading the refined data into a SQL database, and building an interactive Power BI dashboard connected directly to SQL.

The objective is to generate actionable business insights for real estate firms regarding market trends, builder performance, pricing strategies, booking conversion, and buyer behavior.

---

## 🎯 Business Objectives

- Analyze luxury housing market trends across Bengaluru micro-markets.
- Identify top-performing builders and revenue contributors.
- Understand booking conversion patterns.
- Evaluate the impact of amenities on booking success.
- Analyze buyer preferences and housing configurations.
- Support investment and pricing decisions through data-driven insights.

---

## 🛠️ Technologies Used

### Python
- Pandas
- NumPy
- SQLAlchemy
- PyMySQL

### Database
- MySQL

### Visualization
- Power BI

### Version Control
- Git & GitHub

---

## 📂 Dataset Information

**Dataset Size:** 100,000+ Records

### Key Columns

- Project_ID
- Micro_Market
- Builder
- Ticket_Price_Cr
- Configuration
- Possession_Status
- Amenity_Score
- Booking_Status
- Purchase_Quarter
- Sales_Channel
- Buyer_Type
- Buyer_Comments

---

# 🔄 Project Workflow

## Step 1: Data Cleaning & Preprocessing (Python)

### Tasks Performed

- Removed duplicate records
- Handled missing values
- Standardized builder and micro-market names
- Converted data types
- Created derived features

### Feature Engineering

- Price_per_Sqft
- Booking_Flag
- Quarter_Number

### Libraries Used

```python
import pandas as pd
import numpy as np
```

---

## Step 2: Load Data into MySQL

### Database Connection

```python
from sqlalchemy import create_engine

engine = create_engine(
    "mysql+pymysql://username:password@localhost/luxury_housing"
)
```

### Insert Data

```python
df.to_sql(
    'luxury_housing',
    con=engine,
    if_exists='replace',
    index=False
)
```

---

## Step 3: SQL Validation

### Total Records

```sql
SELECT COUNT(*)
FROM luxury_housing;
```

### Booking Status Analysis

```sql
SELECT Booking_Status,
COUNT(*)
FROM luxury_housing
GROUP BY Booking_Status;
```

### Average Price per Builder

```sql
SELECT Builder,
AVG(Ticket_Price_Cr)
FROM luxury_housing
GROUP BY Builder;
```

---

## 📊 Power BI Dashboard

### Dashboard Features

- Builder Performance Analysis
- Market Trend Analysis
- Booking Conversion Metrics
- Amenity Score Impact
- Configuration Demand Analysis
- Quarterly Sales Trends
- Revenue KPIs
- Interactive Filters and Slicers

### Filters Used

- Builder
- Quarter
- Micro Market
- Buyer Type

---

## 📈 Key Business Insights

### Market Trends

- Identified high-growth micro-markets.
- Tracked booking patterns across quarters.

### Builder Performance

- Ranked builders by revenue and average ticket size.
- Identified top-performing builders.

### Booking Conversion

- Compared booking conversion rates across micro-markets.
- Evaluated sales channel effectiveness.

### Buyer Preferences

- Analyzed demand for different housing configurations.
- Studied buyer behavior patterns.

### Amenity Impact

- Examined relationship between amenity scores and booking success.

---

## 📊 Power BI Visualizations

- Line Charts
- Bar Charts
- KPI Cards
- Scatter Plots
- Donut Charts
- Matrix Tables
- Map Visualizations
- Slicers & Filters

---

## 📁 Project Structure

```text
Luxury-Housing-Sales-Analysis/
│
├── Data/
│   └── luxury_housing.csv
│
├── Python/
│   └── housing_analysis.ipynb
│
├── SQL/
│   ├── schema.sql
│   ├── validation_queries.sql
│
├── PowerBI/
│   └── Luxury_Housing_Dashboard.pbix
│
├── Screenshots/
│   ├── dashboard_1.png
│   ├── dashboard_2.png
│
└── README.md
```

---

## 🚀 Project Deliverables

### Python

- Data Cleaning
- Feature Engineering
- SQL Data Loading

### SQL

- Database Schema
- Validation Queries
- Aggregation Queries

### Power BI

- Interactive Dashboard
- KPI Metrics
- Market Insights

### Documentation

- Workflow Explanation
- SQL Queries
- Dashboard Screenshots
- Business Insights

---

## 📚 Skills Demonstrated

- Data Cleaning
- Data Transformation
- Feature Engineering
- SQL Querying
- Database Management
- Power BI Dashboarding
- Data Visualization
- Business Intelligence
- Exploratory Data Analysis (EDA)
- Real Estate Analytics

---

## 👨‍💻 Author

**Surendar K**

Data Analytics Project – Luxury Housing Sales Analysis (Bengaluru)
