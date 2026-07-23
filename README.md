# Customer Churn Predictor

Customer churn prediction pipeline using Logistic Regression, Random Forest, and XGBoost with SHAP interpretability.
Built as an ML portfolio project focused on customer analytics and predictive modeling.

## Overview

This project builds a machine learning pipeline to predict customer churn for a telecom company using the IBM Telco
Customer Churn dataset. Three models are trained and compared, with Logistic Regression selected as the best performer
based on recall. SHAP values are used to interpret the model's predictions and identify the key drivers of customer 
churn risk.

## Dataset

- **Source:** IBM Telco Customer Churn dataset via Kaggle
- **Size:** 7,043 customers, 21 features
- **Target:** Churn (Yes/No)

## Environment

- **Python 3.12**
- **Libraries:** pandas, matplotlib, seaborn, scikit-learn, xgboost, shap, imbalanced-learn

## Development Log

### Session 0: Project Setup
**Date:** July 15, 2026

Project created, dataset downloaded, GitHub repository created, virtual environment configured, 
dependencies installed, notebook and README drafted.

### Session 1: Exploratory Data Analysis
**Date:** July 15, 2026

Added Introduction and Methods sections to notebook. Completed Data Analysis section including data loading, inspection,
TotalCharges investigation, and class distribution visualization. Dataset confirmed at 7,043 customers across
21 columns with a 26.5% churn rate. Identified 11 rows with empty *TotalCharges* belonging to customers with zero 
tenure, to be handled in preprocessing.

### Session 2: Preprocessing
**Date:** July 16, 2026

Completed Data Preprocessing section. Dropped *customerID*, fixed *TotalCharges*, encoded target and categorical 
features, scaled numerical features, split data 80/20, and applied SMOTE to balance training set 
(4,138 churned vs 4,138 not churned).

### Session 3: Modeling, Training, and Results
**Date:** July 17, 2026

Completed Models & Training section. Trained Logistic Regression, Random Forest, and XGBoost. Logistic Regression 
selected as best model with ROC-AUC of 0.8492 and recall of 0.76 on churned customers. Added SHAP interpretability 
with bar and waterfall plots. Completed all written sections including Abstract, Results, Discussion, and Conclusion.

### Session 4: Project Review
**Date:** July 23, 2026

- Edited README for clarity
- Edited notebook text sections for clarity
- revised code comments for readability