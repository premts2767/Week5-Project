# Customer Sales Analysis using Pandas

An advanced data science and business intelligence project developed using Python and Pandas for the Week 5 internship submission. This project analyzes customer behavior, sales trends, and churn patterns to deliver actionable business recommendations.

---

## 📋 Project Overview
This repository contains a comprehensive data analysis pipeline that integrates customer profiling from churn records with transactional details from sales logs. By cleaning, transforming, and querying the data, the project establishes a unified view of the customer base, reveals temporal purchasing patterns, and computes advanced business performance metrics.

---

## 🎯 Objectives
- **Data Integration & Preparation**: Merge disparate datasets using standardized join keys and handle messy text/null records.
- **Advanced Data Manipulation**: Demonstrate advanced Pandas functionalities including multi-level grouping and aggregations, multi-conditional querying, complex text standardizations, and pivot tables.
- **Customer Lifetime & Behavior Analysis**: Categorize customer cohorts, calculate purchase frequencies, and explore regional customer distributions.
- **Sales Trend Analysis**: Track seasonal performance, isolate top-selling products, and conduct Pareto (80/20) analysis on customer revenue contributions.
- **Executive Reporting**: Produce high-quality business summaries, visualizations, and data-driven recommendations to optimize customer retention and revenue.

---

## 📊 Dataset Descriptions
The analysis is performed on two existing CSV files in the workspace:

1. **`customer_churn.csv`** (500 records)
   - Contains demographic and subscription profiles.
   - **Fields**: `CustomerID`, `Tenure` (months with company), `MonthlyCharges`, `TotalCharges` (historical billings), `Contract` (e.g. Month-to-month, One year, Two year), `PaymentMethod`, `PaperlessBilling`, `SeniorCitizen`, `Churn` (1 if left, 0 if active).

2. **`sales_data.csv`** (100 records)
   - Contains transaction-level logs.
   - **Fields**: `Date`, `Product` (e.g. Laptop, Phone, Tablet, Headphones, Monitor), `Quantity`, `Price`, `Customer_ID` (links to customer churn details), `Region` (East, West, North, South), `Total_Sales`.

---

## 🛠️ Required Libraries & Installation
This project requires Python 3.8+ and standard scientific computing libraries.

### Installation Steps
1. Navigate to the project directory:
   ```bash
   cd week5
   ```
2. Install dependencies using pip:
   ```bash
   pip install -r requirements.txt
   ```

All required libraries are listed in `requirements.txt`:
- **pandas**: Data loading, cleaning, manipulation, and merging.
- **numpy**: Numerical operations and conditional formatting.
- **matplotlib**: Publication-quality plots and charts.
- **jupyter**: To run and view the interactive analysis notebook.

---

## 🚀 How to Run
To view and execute the analysis:
1. Start the Jupyter Notebook server:
   ```bash
   jupyter notebook
   ```
2. Open `customer_analysis.ipynb` in the Jupyter interface.
3. Select **Kernel > Restart & Run All** to execute all code blocks and generate the interactive visualizations and output tables.

To view the static report directly, read [analysis_report.md](file:///c:/Users/ROG/Desktop/Documents/Internship/week5/analysis_report.md).

---

## 📁 Project Structure
```text
week5/
│
├── customer_churn.csv      # Provided customer profile dataset
├── sales_data.csv          # Provided transaction dataset
├── customer_analysis.ipynb # Interactive Python/Pandas analysis notebook
├── analysis_report.md      # Markdown Executive Summary and Business Insights
├── requirements.txt        # Package dependencies list
└── README.md               # Project documentation (this file)
```

---

## ✨ Features
- **Aesthetic Design**: Visualizations are styled with custom, modern HSL-tailored palettes, gridlines, clear annotations, and sans-serif typography.
- **Robust Schema Mapping**: Standardizes mismatched ID fields (`CustomerID` vs `Customer_ID`) and creates missing attributes dynamically (e.g., custom product `Category` mapping).
- **Executive Dashboard**: Integrates multiple data insights into 5 key visualizations:
  1. *Bar Chart*: Revenue by Product & Category.
  2. *Line Chart*: Monthly Sales Trends.
  3. *Pie Chart*: Regional Revenue Distribution.
  4. *Histogram*: Distribution of Monthly Charges.
  5. *Scatter Plot*: Customer Tenure vs. Total Charges colored by Churn Status.
- **Advanced Aggregations & Pivot Tables**: Utilizes multi-index structures, margins, and custom naming to extract readable summaries.

---

## 📈 Expected Outputs
- **Statistical Summaries**: Explicit reports on null counts, shapes, and metrics.
- **Merged Dataset**: A unified DataFrame combining transactional and behavioral variables.
- **Business Answers**: Actionable details on:
  - Highest-value customer cohorts.
  - Seasonal peaks (e.g., Q1 vs Q2).
  - Most and least profitable product categories.
  - Churn indicators and recommendations to reduce attrition.

---

## 🔮 Future Improvements
- Implement automated ETL tests for input data validation.
- Expand visual dashboard with interactive plotting tools (e.g., Plotly).
- Incorporate basic machine learning classifiers (e.g., Logistic Regression, Random Forest) to predict churn probabilities.
