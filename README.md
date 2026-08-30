# Customer Churn Analysis Using Python

## Project Overview

This project analyzes a simulated customer dataset to identify the main factors associated with customer churn. It also creates a rule-based risk-scoring system to identify active customers who may leave the company.

## Project Objectives

* Clean missing and duplicate data
* Calculate the overall customer churn rate
* Analyze churn by contract, internet service and payment method
* Examine the effect of tenure, monthly charges and support tickets
* Segment customers into low, medium and high-risk groups
* Generate actionable customer-retention recommendations

## Tools and Technologies

* Python
* Pandas
* Matplotlib
* Seaborn
* Jupyter Notebook
* Microsoft Excel

## Data Cleaning

* Original records: 1,000
* Duplicate records removed: 10
* Missing `Total_Charges` values handled: 18
* Final cleaned records: 990
* Remaining missing values: 0
* Remaining duplicates: 0

## Key Findings

* The overall customer churn rate was **30.20%**.
* Month-to-month customers had the highest contract churn rate at **40.77%**.
* Fiber Optic customers had a churn rate of **43.08%**.
* Electronic-check customers had the highest payment-method churn rate at **36.28%**.
* Churned customers paid higher average monthly charges: **79.39**, compared with **68.10** for retained customers.
* The churn rate increased from **20.25%** for customers with zero support tickets to **45.24%** for customers with five tickets.
* High-risk customers had a churn rate of **53.79%**.
* The analysis identified **61 active high-risk customers** for priority retention campaigns.

## Business Recommendations

* Encourage month-to-month customers to select annual contracts using loyalty benefits or discounts.
* Investigate Fiber Optic pricing, technical reliability and customer complaints.
* Prioritize customers who raise multiple support tickets.
* Simplify the electronic-check payment process and promote automatic payments.
* Contact active high-risk customers with personalized retention offers.

## Project Files

* `Customer_Churn_Analysis.ipynb` — complete Python analysis and visualizations
* `customer_churn_analysis_dataset.xlsx` — original practice dataset
* `cleaned_customer_churn_data.xlsx` — cleaned customer data
* `customer_churn_final_analysis.xlsx` — final analysis with high-risk customer list

## Conclusion

The project demonstrates how Python can be used to clean customer data, discover churn patterns, visualize business insights and create an actionable customer-risk segmentation system.
