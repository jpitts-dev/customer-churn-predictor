# Customer Churn Predictor

Customer churn prediction pipeline using Logistic Regression, Random Forest, and XGBoost with SHAP interpretability.
Built as an ML portfolio project targeting industry applications in customer analytics and predictive modeling.

## Overview

This project builds an end-to-end machine learning pipeline to predict customer churn for a telecom company.
Currently in development.

## Dataset

- **Source:** IBM Telco Customer Churn dataset via Kaggle
- **Size:** 7,043 customers, 21 features
- **Target:** Churn (Yes/No)

## Environment

- **Python 3.12**
- **Libraries:** pandas, numpy, matplotlib, seaborn, scikit-learn, xgboost, shap, imbalanced-learn

## Development Log

### Session 0 -- July 15, 2026
Project initialized, dataset downloaded, Repository created, virtual environment configured, dependencies installed, 
and README drafted.

### Session 1: -- July 15, 2026
Added Introduction and Methods sections to notebook. Completed Data analysis section including data loading, inspection,
TotalCharges investigation, and class distribution visualization. Dataset confirmed at 7,043 customers across
21 columns with a 26.5% churn rate. Identified 11 rows with empty TotalCharges due to zero tenure, to be handled
in preprocessing.