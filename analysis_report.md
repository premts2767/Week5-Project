# Executive Summary: Customer Sales & Behavior Analysis
**Week 5 Internship Project Submission – Customer Sales Analysis using Pandas**  
**Date:** June 2026  
**Status:** Completed

---

## 📈 Key Business Metrics Summary

Below is an overview of the key corporate performance indicators extracted from the integrated sales and customer churn datasets:

| Metric | Value | Details / Insights |
| :--- | :--- | :--- |
| **Total Revenue** | **$12,365,048.00** | Cumulative billing across all 100 transactions |
| **Total Transacting Customers** | **100** | Unique customer IDs present in the sales database |
| **Average Order Value (AOV)** | **$123,650.48** | Mean sales amount per order transaction |
| **Top Spending Customer** | **CUST016 ($373,932.00)** | Active, Month-to-month contract, 65-month tenure |
| **Best Performing Region** | **North ($3,983,635.00)** | Contributed **32.22%** of total sales revenue |
| **Best Product Category** | **Mobile Devices ($5,743,734.00)** | Combined sales of Phone and Tablet products (**46.45%** share) |
| **Best Selling Single Product** | **Laptop ($3,889,210.00)** | Highest individual product revenue (**31.45%** share) |
| **Corporate Churn Rate** | **10.60%** | 53 churned customers out of 500 total profiles |
| **Transacting Churn Rate** | **10.00%** | 10 churned customers out of 100 sales accounts |

---

## 📊 Detailed Financial Performance

### 1. Revenue by Product Category
Our product line is grouped into four core categories. **Mobile Devices** represents the dominant business driver:

- **Mobile Devices** (Phones + Tablets): **$5,743,734.00** *(46.45% share)*
- **Computers** (Laptops): **$3,889,210.00** *(31.45% share)*
- **Audio Accessories** (Headphones): **$1,384,033.00** *(11.19% share)*
- **Peripherals** (Monitors): **$1,348,071.00** *(10.90% share)*

### 2. Regional Revenue Performance
Sales are distributed across four geographic territories. The northern and southern regions represent over **62%** of all billing:

- **North**: **$3,983,635.00** *(32.22% share, 27 orders, $147,542.04 Avg Order)*
- **South**: **$3,737,852.00** *(30.23% share, 30 orders, $124,595.07 Avg Order)*
- **East**: **$2,519,639.00** *(20.38% share, 18 orders, $139,979.94 Avg Order)*
- **West**: **$2,123,922.00** *(17.18% share, 25 orders, $84,956.88 Avg Order)*

### 3. Monthly Sales and Seasonality
Temporal analysis over the transacting period (January through April 2024) reveals a strong Q1, followed by a dramatic drop-off in April:

- **January**: **$4,120,524.00** *(33.32% share, 31 transactions)*
- **February**: **$2,656,050.00** *(21.48% share, 29 transactions)*
- **March**: **$4,485,006.00** *(36.27% share, 30 transactions)*
- **April**: **$1,103,468.00** *(8.92% share, 10 transactions)*  
  *(Note: The low volume in April suggests an incomplete reporting cycle or data truncating.)*

---

## 👥 Customer Profile & Behavioral Insights

### 1. Pareto Revenue Concentration (46.8% Rule)
Revenues are heavily concentrated in a small group of high-value clients:
- The **Top 10%** of transacting customers (10 accounts) contribute **26.96%** ($3.33M) of total sales.
- The **Top 20%** of transacting customers (20 accounts) contribute **46.81%** ($5.79M) of total sales.
- This highlights a critical business risk: nearly half of all transaction revenue depends on just one-fifth of the customer base.

### 2. Contract Types vs. Sales
Analyzing sales distribution based on customer contract structures reveals the following:
- **One Year Contracts**: **$5,216,183.00** *(36 customers, $144,893.97 Avg order value)*
- **Month-to-month Contracts**: **$3,766,277.00** *(35 customers, $107,607.91 Avg order value)*
- **Two Year Contracts**: **$3,382,588.00** *(29 customers, $116,640.97 Avg order value)*

### 3. Payment Methods and Order Values
Electronic checks represent the lowest order count but have the highest average transaction size, while credit cards represent the highest volume:
- **Electronic Check**: **$3,508,730.00** *(27 transactions, $129,952.96 Avg order)*
- **Bank Transfer**: **$4,516,833.00** *(36 transactions, $125,467.58 Avg order)*
- **Credit Card**: **$4,339,485.00** *(37 transactions, $117,283.38 Avg order)*

---

## 🔑 Answers to Key Business Questions

### Q1: Who are the most valuable customers?
The most valuable customers are our top-spending transacting accounts. The three highest-value customers are:
1. **CUST016** ($373,932.00, East region)
2. **CUST007** ($363,870.00, South region)
3. **CUST083** ($350,888.00, North region)

**Positive Insight:** All top 10 transacting customers are currently **Active** (non-churned). However, because the top customer CUST016 is on a Month-to-month contract (65 months tenure), they represent an immediate risk and should be transitioned to a long-term agreement.

### Q2: Which products perform best?
- **Laptops** are the best-performing individual product, generating **$3.89M (31.5%)** in sales.
- **Tablets** and **Phones** follow closely, bringing in **$2.88M** and **$2.86M** respectively.
- Collectively, **Mobile Devices** (Phones + Tablets) represent our strongest product category, accounting for **46.5%** of all corporate sales revenue.

### Q3: Which regions generate the highest sales?
- The **North** region generates the highest revenue at **$3.98M (32.22%)**, with an average transaction value of **$147,542.04** (the highest among all regions).
- The **South** region is a close second, bringing in **$3.74M (30.23%)** across 30 transactions.
- The **West** region is the weakest performer, accounting for **$2.12M (17.18%)**, driven by a much lower average order size of **$84,956.88**.

### Q4: What seasonal trends are visible?
- Sales peaked in **March** ($4.49M) and **January** ($4.12M), accounting for over **69%** of cumulative annual sales.
- A minor sales dip occurred in **February** ($2.66M).
- **April** shows an abrupt decline to **$1.10M**, which represents a **75% drop** from March. This is likely an artifact of partial data collection rather than actual consumer behavior, and should be cross-referenced with IT database logs.

### Q5: How can customer retention be improved?
- **Lock In Month-to-Month Cohorts**: Within the general customer database, the churn rate for Month-to-month contracts is **16.6%**, compared to just **1.18%** for One-year and **0.59%** for Two-year contracts. Eliminating monthly rolling contracts or offering pricing discounts to incentivize annual terms will directly reduce churn.
- **Target Early-Stage Customers**: Correlation analysis shows a strong negative relationship between Tenure and Churn (**-0.51**). Customers who have been with the company for less than 12 months represent the highest risk of attrition. Implementing dedicated onboarding programs during the first year is key.
- **Monitor High-Bill Accounts**: A positive correlation of **0.16** exists between Monthly Charges and Churn. Customers with higher monthly bills are more likely to leave. Introducing bundle discounts or loyalty credits for high-value accounts will mitigate this pricing sensitivity.

---

## 🚀 Strategic Recommendations

1. **Establish a High-Value Key Account Program**
   Given that the top 20% of customers represent **46.8%** of total sales, a dedicated key account management team should be established. Top-spending customers like CUST016 and CUST007 should receive direct relationship coverage, VIP support, and early access to new products.
   
2. **Drive Monthly-to-Annual Contract Migrations**
   Because Month-to-month customers exhibit a churn rate **14-28 times higher** than annual contract signees, marketing campaigns should target monthly customers (especially high-value accounts like CUST016) with incentive discounts (e.g., "Get 2 Months Free") to convert them to 1-year or 2-year agreements.

3. **Reallocate Regional Marketing Budgets**
   The North and South regions generate **62.5%** of all sales. Marketing spend should be reallocated to double-down on these high-performing territories. Simultaneously, a diagnostic review of the West region should be conducted to address its low average order value ($84,956.88 vs. North's $147,542.04).

4. **Address Early Tenure Churn (First 12 Months)**
   Introduce a proactive "Customer Success" touchpoint at the 3-month and 6-month marks for all new subscribers. Early-stage churn is the primary driver of customer attrition, and active engagement during this window is highly effective at stabilizing tenure.

5. **Cross-Sell Computers and Peripherals to Mobile Users**
   Since Mobile Devices contribute **46.5%** of revenue, there is a substantial cross-selling opportunity. Mobile device buyers should be targeted with automated email campaigns promoting complementary Laptops (Computers) and Monitors (Peripherals).
