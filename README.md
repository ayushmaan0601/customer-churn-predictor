# Customer Churn Predictor

A machine learning project to predict customer churn 
using the IBM Telco dataset.

## Problem Statement
Predicting which customers are likely to leave a telecom 
company, enabling proactive retention strategies.

## Dataset
- IBM Telco Customer Churn Dataset
- 7,043 customers | 20 features

## Approach
- Exploratory Data Analysis (EDA)
- Feature Engineering & Encoding
- Logistic Regression vs Random Forest comparison

## Results
- Random Forest: ~80% Accuracy | ~0.85 AUC
- Top churn drivers: Tenure, Monthly Charges, Contract Type

## Business Insight
New customers on month-to-month contracts with high 
monthly charges are highest churn risk. A targeted 
retention campaign for this segment could meaningfully 
reduce revenue loss.

## Tech Stack
Python | Pandas | Scikit-Learn | Matplotlib | Seaborn

## How to Run
Open `customer_churn_predictor.ipynb` in Google Colab 
or Jupyter Notebook and run all cells sequentially.
