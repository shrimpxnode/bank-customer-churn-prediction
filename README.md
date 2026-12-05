# Bank Customer Churn Prediction

## Project Overview

This project focuses on predicting bank customer churn using classical machine learning algorithms and statistical data analysis.

The objective is to identify customers who are likely to leave the bank and investigate the factors associated with customer churn.

## Dataset

The dataset contains information about 10,000 bank customers, including demographic characteristics, financial indicators, and customer activity.

- Task: Binary classification
- Target variable: `Exited`
- Customer churn rate: 20.37%
- Dataset: [Churn Modelling Dataset — Kaggle](https://www.kaggle.com/datasets/aakash50897/churn-modellingcsv)

## Project Workflow

- Exploratory Data Analysis (EDA)
- Statistical hypothesis testing
- Effect size estimation
- Data preprocessing
- Feature encoding and scaling
- Model training
- Stratified 5-fold cross-validation
- Model evaluation
- Feature importance analysis

## Statistical Methods

- Welch's t-test
- Pearson's chi-square test
- Confidence intervals
- Cohen's d
- Cramér's V

## Machine Learning Models

| Model | ROC-AUC (CV) | Average Precision (CV) |
|---|---:|---:|
| DummyClassifier | 0.5000 | 0.2037 |
| Logistic Regression | 0.8314 | 0.6168 |
| Random Forest | 0.8490 | 0.6658 |
| CatBoost | **0.8606** | **0.6960** |

CatBoost achieved the highest mean cross-validation scores among the evaluated models.

## Final Model Performance

CatBoost was selected for evaluation on the test dataset.

| Metric | Test Score |
|---|---:|
| Accuracy | 0.8715 |
| Precision | 0.7907 |
| Recall | 0.5012 |
| F1-score | 0.6135 |
| ROC-AUC | 0.8600 |
| Average Precision | 0.7148 |

## Key Findings

- Customers who churned were approximately 7.43 years older on average.
- Customer churn was associated with geography and customer activity.
- The relationship between the number of banking products and churn was non-monotonic.
- Age, number of products, and account balance were the three most important features in the CatBoost model.

## Limitations

The final model identifies approximately half of the customers who churn at the default classification threshold.

Exploratory analysis was conducted before the train-test split, which limits the independence of the final evaluation. The dataset also lacks a clearly documented prediction horizon.

## Technologies

Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy, Scikit-learn, CatBoost, KaggleHub.


The dataset is downloaded automatically using KaggleHub.
