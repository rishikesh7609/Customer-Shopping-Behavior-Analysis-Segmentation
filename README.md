# Customer Shopping Behavior Analysis

## Overview

This project analyzes customer shopping behavior using transactional data from 3,900 purchases across multiple product categories. The goal is to uncover customer spending patterns, purchasing preferences, subscription trends, and business opportunities through data analytics and visualization.

The project follows a complete analytics workflow:

* Data Cleaning & Exploration using Python
* Business Analysis using SQL (PostgreSQL)
* Interactive Dashboard Development using Power BI
* Business Reporting and Presentation using Gamma AI

---

## Dataset

### Dataset Information

* Total Records: 3,900
* Total Features: 18
* Domain: Retail / E-Commerce
* Data Type: Customer Transactions

### Key Attributes

* Customer Demographics (Age, Gender, Location)
* Purchase Details (Item Purchased, Category, Season, Color, Size)
* Customer Behavior (Previous Purchases, Frequency of Purchases)
* Marketing Information (Discount Applied, Subscription Status)
* Customer Feedback (Review Rating)
* Shipping Preferences

### Data Quality

* 37 missing values found in the Review Rating column.
* Missing values were handled using category-wise median imputation.

---

## Tools & Technologies

### Programming

* Python
* Pandas
* NumPy

### Data Visualization

* Matplotlib
* Seaborn
* Power BI

### Database

* PostgreSQL
* SQL

### Reporting

* Gamma AI
* Microsoft PowerPoint

---

## Project Workflow

### 1. Data Loading

* Imported dataset using Pandas.
* Examined structure and data types.
* Generated descriptive statistics.

### 2. Data Cleaning

* Handled missing values.
* Renamed columns using snake_case naming convention.
* Removed redundant features.
* Validated data consistency.

### 3. Feature Engineering

Created additional features such as:

* Age Group
* Purchase Frequency Days

These features helped improve customer segmentation and business analysis.

### 4. Exploratory Data Analysis (EDA)

Performed analysis to understand:

* Customer demographics
* Purchase behavior
* Revenue patterns
* Product popularity
* Review trends
* Subscription impact

### 5. SQL Business Analysis

Business questions answered using PostgreSQL:

* Revenue by Gender
* High-Spending Discount Users
* Top 5 Products by Rating
* Shipping Type Comparison
* Subscribers vs Non-Subscribers Analysis
* Discount-Dependent Products
* Customer Segmentation
* Top Products by Category
* Repeat Buyer Analysis
* Revenue by Age Group

### 6. Power BI Dashboard

Developed an interactive dashboard to visualize:

* Customer Distribution
* Revenue Analysis
* Subscription Status
* Category-wise Revenue
* Category-wise Sales
* Revenue by Age Group
* Average Purchase Amount
* Average Customer Rating

---

## Dashboard Features

### KPI Cards

* Total Customers: 3.9K
* Average Purchase Amount: $59.76
* Average Review Rating: 3.75

### Interactive Filters

* Gender
* Category
* Subscription Status
* Shipping Type

### Visualizations

* Revenue by Category
* Sales by Category
* Revenue by Age Group
* Subscription Distribution

---

## Key Insights

* Male customers generated higher revenue than female customers.
* Express shipping users spent slightly more on average.
* Loyal customers represented the largest customer segment.
* Subscribers generated significant revenue but formed a smaller percentage of customers.
* Clothing and accessories contributed the highest sales volume.
* Young adults generated the highest overall revenue.

---

## Business Recommendations

* Increase subscription adoption through exclusive offers.
* Introduce loyalty programs for repeat buyers.
* Optimize discount strategies to protect profit margins.
* Promote top-rated products in marketing campaigns.
* Target high-revenue customer age groups with personalized promotions.

---

## Project Structure

```text
Customer-Shopping-Behavior-Analysis/
│
├── Dataset/
│   └── shopping_data.csv
│
├── Python/
│   ├── data_cleaning.ipynb
│   ├── eda_analysis.ipynb
│
├── SQL/
│   └── business_queries.sql
│
├── PowerBI/
│   └── customer_dashboard.pbix
│
├── Report/
│   └── project_report.pdf
│
├── Presentation/
│   └── gamma_presentation.pptx
│
└── README.md
```

---

## How to Run

### Python Analysis

```bash
pip install pandas numpy matplotlib seaborn
```

Run:

```bash
jupyter notebook
```

Open and execute the notebooks in the Python folder.

### SQL Analysis

1. Create a PostgreSQL database.
2. Import the cleaned dataset.
3. Execute SQL queries from the SQL folder.

### Power BI Dashboard

1. Open the `.pbix` file.
2. Refresh the dataset connection.
3. Explore the dashboard and insights.

---

## Results

This project demonstrates an end-to-end Data Analytics workflow, transforming raw transactional data into actionable business insights through Python, SQL, and Power BI. The findings can help businesses improve customer engagement, optimize marketing strategies, and increase revenue.

---

## Author

**Rishikesh Sinha**

Aspiring Data Analyst | SQL | Python | Power BI | Data Visualization
