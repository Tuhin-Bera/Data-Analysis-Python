# Telecom Customer Churn Prediction & Advanced Customer Analytics

## Project Overview

This project focuses on predicting customer churn and developing advanced customer analytics solutions using Machine Learning, Statistical Analysis, and Causal Inference techniques.

The objective is not only to identify customers who are likely to leave a telecom service but also to understand why they leave, estimate their future customer lifetime value (CLV), identify customer segments, and develop data-driven retention strategies.

Using the Telco Customer Churn dataset, this project combines predictive modeling, survival analysis, uplift modeling, and customer segmentation to transform customer data into actionable business insights.

## Business Objectives

- Predict which customers are likely to churn.
- Identify the key factors influencing customer churn.
- Estimate customer survival probability and expected tenure.
- Calculate Customer Lifetime Value (CLV).
- Identify customers who are most likely to respond to retention campaigns.
- Segment customers based on churn risk and business value.
- Develop targeted customer retention strategies.

## Technologies & Tools

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Manipulation | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn, LightGBM |
| Model Explainability | SHAP |
| Survival Analysis | Lifelines |
| Uplift Modeling | CausalML |
| Database Connectivity | SQLAlchemy |
| Development Environment | Jupyter Notebook |

## Dataset Description

**Dataset:** Telco Customer Churn

The dataset contains customer information, including:

- Customer demographics (gender, senior citizen, partner, dependents).
- Account information (tenure, contract, payment method).
- Service subscriptions (Internet service, Online Security, Tech Support, Streaming services).
- Financial information (Monthly Charges and Total Charges).
- Customer churn status.

The target variable is `Churn`, which indicates whether a customer has left the telecom service.

## Project Workflow

### 1. Data Loading & Preprocessing

- Loaded the Telco Customer Churn dataset using Pandas.
- Handled missing and blank values in `TotalCharges`.
- Converted financial columns into numeric formats.
- Created a binary churn target variable.
- Prepared the dataset for exploratory analysis and modeling.

### 2. Exploratory Data Analysis (EDA)

Analyzed customer churn patterns using visualizations.

Key areas explored:

- Overall customer churn distribution.
- Customer tenure distribution.
- Churn rate by contract type.
- Churn rate by Internet service type.
- Relationship between customer services and churn.

### 3. Feature Engineering

Created additional features to improve predictive modeling.

Engineered features include:

- Tenure groups.
- Total number of subscribed services.
- Technical support and online security indicators.
- Contract risk score.
- Electronic check payment indicator.
- Automatic payment indicator.
- Paperless billing indicator.
- Historical average monthly charges.
- Monthly charge ratio.
- Family composition indicator.
- High monthly spender indicator.

### 4. Churn Prediction Using LightGBM

Developed a LightGBM classification model to predict customer churn.

Model configuration includes:

- 80/20 train-test split.
- Stratified sampling.
- Handling class imbalance using `scale_pos_weight`.
- Early stopping.
- Native categorical feature handling.

**Evaluation Metrics:**

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC

Model performance is evaluated using a confusion matrix and ROC curve.

### 5. Model Explainability Using SHAP

Applied SHAP (SHapley Additive exPlanations) to understand model predictions.

Analysis includes:

- Global feature importance.
- SHAP Beeswarm summary plot.
- Individual customer-level explanations.
- SHAP Waterfall plot for high-risk customers.

This helps identify the factors contributing to individual customer churn predictions.

### 6. Survival Analysis

Used survival analysis to estimate customer retention patterns over time.

Techniques implemented:

**Kaplan-Meier Estimator**
- Estimated overall customer survival probability.
- Compared survival curves across different contract types.

**Log-Rank Test**
- Compared survival distributions between Month-to-month and Two-year contract customers.

**Cox Proportional Hazards Model**
- Evaluated how customer characteristics influence churn hazard.
- Analyzed hazard ratios and statistical significance.
- Estimated customer survival functions and median survival tenure.

### 7. Uplift Modeling & Retention Strategy

Implemented an S-Learner using CausalML to estimate Individual Treatment Effects (ITE).

The objective is to identify customers who may benefit from retention interventions.

Customers are classified into four strategic segments:

| Segment | Meaning | Retention Strategy |
|---|---|---|
| Persuadables | High churn risk and positive treatment uplift | Prioritize retention campaigns |
| Lost Causes | High churn risk but low expected uplift | Avoid expensive interventions |
| Sure Things | Lower churn risk | Maintain existing engagement |
| Sleeping Dogs | Negative estimated treatment uplift | Avoid potentially harmful interventions |

A churn-risk versus treatment-uplift scatter plot visualizes the customer segments.

**Note:** Treatment assignment in this notebook is simulated using a propensity-based random assignment. Therefore, uplift estimates are exploratory
