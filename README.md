# RetailPulse: Retail Sales Performance Analytics & Executive Dashboard

> **An end-to-end Retail Sales Analytics project that transforms over one million retail transactions into actionable business insights using Excel, Python, SQL, and Power BI.**

---

## Project Overview

Businesses generate enormous amounts of transactional data every day. However, raw data alone has little value unless it can be transformed into meaningful insights that support business decisions.

RetailPulse is an end-to-end Sales Analytics and Business Intelligence project developed to demonstrate the complete analytics workflow—from understanding the business problem to delivering executive-level insights through data visualization.

Rather than focusing solely on building dashboards, this project follows the same structured approach that would be used in a real business environment.

The project covers:

- Business Understanding
- Data Quality Assessment
- Data Cleaning
- Feature Engineering
- Exploratory Data Analysis (EDA)
- SQL Business Analysis
- Power BI Dashboard Development
- Business Insights
- Strategic Recommendations

The ultimate objective is to help business stakeholders understand sales performance, customer behaviour, product performance, and revenue trends to support informed decision-making.

---

# Business Scenario

Imagine you have just been hired as a Data Analyst by a UK-based online retail company.

The company has been collecting sales transactions for years but lacks a structured reporting system.

Management wants to answer important business questions such as:

- Which products generate the most revenue?
- Which countries contribute the highest sales?
- Which customers are most valuable?
- How do sales fluctuate throughout the year?
- Which products experience the highest return rates?
- Where should marketing efforts be focused?
- Which business metrics should executives monitor regularly?

As the Data Analyst, your responsibility is to transform raw transactional data into insights that support strategic business decisions.

---

# Business Objectives

The objectives of this project are to:

- Assess the quality of the raw sales data.
- Clean and prepare the dataset for analysis.
- Identify sales trends over time.
- Evaluate product performance.
- Analyze customer purchasing behaviour.
- Compare sales performance across countries.
- Build executive-level KPIs.
- Develop an interactive Power BI dashboard.
- Provide actionable recommendations based on the findings.

---

# Dataset Information

## Dataset

Online Retail II Dataset

Source:
UCI Machine Learning Repository

Period Covered:

- Year 2009–2010
- Year 2010–2011

Combined Dataset:

| Metric | Value |
|---------|-------:|
| Total Records | 1,067,371 |
| Total Columns | 8 |
| Countries | 43 |

Dataset Columns:

| Column | Description |
|----------|-------------|
| Invoice | Invoice Number |
| StockCode | Product Code |
| Description | Product Description |
| Quantity | Quantity Purchased |
| InvoiceDate | Transaction Date |
| Price | Unit Price |
| Customer ID | Customer Identifier |
| Country | Customer Country |

---

# Project Workflow

The project follows the complete analytics lifecycle.

```text
Raw Dataset
        │
        ▼
Business Understanding
        │
        ▼
Data Quality Assessment
        │
        ▼
Data Cleaning
        │
        ▼
Feature Engineering
        │
        ▼
Exploratory Data Analysis
        │
        ▼
SQL Business Analysis
        │
        ▼
Power BI Dashboard
        │
        ▼
Business Insights
        │
        ▼
Business Recommendations
```

---

# Initial Data Exploration

Before performing any analysis, the dataset was first reviewed in Microsoft Excel.

The purpose of this step was to become familiar with the business data before writing any code.

Activities completed included:

- Examined both worksheets individually.
- Created working copies of the raw data.
- Reviewed each column and its business purpose.
- Developed a comprehensive Data Dictionary documenting each variable, its data type, business meaning, and intended analytical use.
- Performed an initial inspection of the dataset structure.

Because the dataset contains more than one million records across two worksheets, Excel became inefficient for further data preparation.

To improve efficiency, scalability, and reproducibility, the project was migrated to Google Colab using Python.

---

# Data Quality Assessment

Using Python (Pandas), both worksheets were merged into a single dataset before a comprehensive data quality assessment was performed.

The assessment focused on identifying potential issues that could affect the reliability of the analysis.

Checks performed included:

- Dataset dimensions
- Column validation
- Data types
- Missing values
- Duplicate records
- Cancelled transactions
- Invalid quantities
- Invalid prices
- Country distribution
- Summary statistics

---

## Data Quality Findings

| Issue | Result |
|---------|--------:|
| Original Records | 1,067,371 |
| Cancelled Orders | 19,494 |
| Records with Quantity ≤ 0 | 22,950 |
| Records with Price ≤ 0 | 6,207 |
| Duplicate Records | 67,250 |
| Countries | 43 |

These findings informed the data cleaning strategy used in the next phase.

---

# Data Cleaning

Data cleaning was performed using Python to improve data quality while preserving meaningful business information.

Cleaning activities included:

✔ Removed cancelled transactions

✔ Removed records with missing product descriptions

✔ Removed transactions with zero or negative quantities

✔ Removed transactions with zero or negative prices

✔ Removed duplicate records

✔ Reset dataset index

Customer IDs with missing values were intentionally retained because they do not impact overall sales analysis. However, these records will be excluded from customer-level analyses where a valid customer identifier is required.

---

## Data Cleaning Summary

| Metric | Value |
|---------|-------:|
| Original Records | 1,067,371 |
| Clean Records | 1,007,909 |
| Records Removed | 59,462 |
| Data Retained | 94.4% |

---

# Feature Engineering

To support deeper business analysis, additional variables will be created from the transaction date.

Planned derived features include:

- Revenue
- Year
- Month
- Month Name
- Quarter
- Day of Week
- Weekday/Weekend Classification

These features will simplify trend analysis and improve dashboard interactivity.

---

# Exploratory Data Analysis (Coming Next)

The exploratory analysis phase will focus on identifying trends, patterns, and anomalies within the cleaned dataset.

Areas to be explored include:

- Revenue distribution
- Monthly sales trends
- Product performance
- Customer purchasing behaviour
- Country performance
- Order characteristics
- Seasonal trends

---

# SQL Business Analysis (Upcoming)

SQL will be used to answer key business questions including:

- What is the total revenue generated?
- Which products generate the highest revenue?
- Which customers spend the most?
- Which countries contribute the highest sales?
- What is the Average Order Value?
- Which months perform best?
- Which products are returned most frequently?

---

# Power BI Dashboard (Upcoming)

The final dashboard will include:

- Executive KPI Cards
- Monthly Revenue Trend
- Top Products
- Country Performance
- Customer Insights
- Sales Distribution
- Interactive Filters

---

# Tools & Technologies

| Tool | Purpose |
|--------|---------|
| Microsoft Excel | Initial data exploration |
| Python | Data quality assessment, cleaning, feature engineering, EDA |
| Pandas | Data manipulation |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| SQL | Business analysis |
| Power BI | Interactive dashboard |
| GitHub | Version control & project documentation |

---

# Repository Structure

```
RetailPulse-Sales-Analytics
│
├── Dataset
├── Documentation
├── Python
├── SQL
├── Power BI
├── Images
├── README.md
```

---

# Project Status

| Phase | Status |
|---------|--------|
| Business Understanding | ✅ Completed |
| Data Dictionary | ✅ Completed |
| Data Quality Assessment | ✅ Completed |
| Data Cleaning | ✅ Completed |
| Feature Engineering | 🟡 In Progress |
| Exploratory Data Analysis | ⏳ Pending |
| SQL Analysis | ⏳ Pending |
| Power BI Dashboard | ⏳ Pending |
| Business Recommendations | ⏳ Pending |

---

# Key Learning Outcomes

Through this project, I aim to demonstrate proficiency in:

- Business understanding
- Data cleaning and preparation
- Exploratory data analysis
- SQL for business intelligence
- Dashboard development
- Data storytelling
- Business recommendation development
- End-to-end analytics workflow

---

# About Me

## BISOLA SOBOWALE

**Data Analyst | Sales Analytics & Business Intelligence**

I am passionate about transforming raw data into actionable business insights that support strategic decision-making. My work focuses on sales analytics, business intelligence, dashboard development, and data storytelling using Excel, SQL, Python, and Power BI.

I believe great analysis starts with understanding the business problem—not just building dashboards.

### Connect with Me

- **LinkedIn:** https://www.linkedin.com/in/kadiri-bisola-
- **GitHub:** https://github.com/BisolaKadiri
