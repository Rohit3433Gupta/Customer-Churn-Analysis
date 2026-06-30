# Customer Churn Analysis 📊

## Problem Statement
Telecom companies lose 15–25% of their customers every year due to churn. 
Acquiring a new customer costs nearly 5x more than retaining an existing 
one. However, companies often lack visibility into **which customers are 
likely to leave and why.**

The goal of this project was to:
- Identify customers with a high risk of churning
- Uncover the **key factors** driving customer churn
- Build a predictive model that flags churn risk for future customers

## Tools Used
- Python (Pandas, Matplotlib, Seaborn, Scikit-learn)
- Random Forest Classification Model

## Approach
1. **Data Cleaning** — Handled missing values and corrected data types 
   (the TotalCharges column contained blank entries)
2. **Exploratory Data Analysis** — Analyzed the relationship between 
   churn and factors such as contract type, tenure, and monthly charges
3. **Visualization** — Created 6 charts to clearly illustrate churn 
   patterns across different customer segments
4. **Predictive Modeling** — Trained a Random Forest model that predicts 
   customer churn with 78.54% accuracy

## Key Insights
- Overall churn rate stands at **26.6%**
- Churn rate by contract type:
  - Month-to-month: **42.7%**
  - One year: **11.3%**
  - Two year: **2.8%**
  
  Customers without a long-term contract churn at nearly 15x the rate 
  of two-year contract customers.
- Customers who churned had an average tenure of **18 months**, compared 
  to **38 months** for customers who stayed — newer customers carry 
  significantly higher churn risk.
- Customers who churned paid a higher average monthly charge (**$74.44**) 
  than those who stayed (**$61.31**), suggesting price sensitivity plays 
  a role in churn.
- Model accuracy: **78.54%**

## Business Recommendation
The company should prioritize retention offers for customers in their 
first 18 months, and incentivize month-to-month customers to switch to 
longer-term contracts through targeted discounts. Pricing strategy for 
higher-tier plans should also be reviewed, given their stronger 
association with churn.

## Dataset
IBM Telco Customer Churn Dataset (7,043 records)