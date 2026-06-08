# 🩺 Diabetes Prediction - ML Pipeline

## Overview
Predicting diabetes using the Pima Indians dataset by comparing 
4 classical ML models end-to-end.

## Pipeline
1. Loading and Data Preprocessing
2. Exploratory Data Analysis
3. Data Preparation (train/test split, scaling)
4. Model Training and Testing (KNN, Decision Tree, Random Forest, Logistic Regression)
5. Analysing Results (accuracy, precision, recall, feature importance)

## Results
| Model | Accuracy |
|---|---|
| Logistic Regression | 75.3% |
| Decision Tree | 74.7% |
| Random Forest | 72.1% |
| KNN | 69.5% |

## 🔍 Key Insight
Plasma glucose is the strongest predictor of diabetes (26% importance),
followed by BMI and age — consistent with clinical literature.
In healthcare, **recall matters more than precision** — missing a 
diabetic patient is more dangerous than a false alarm.

## Tech Stack
Python · scikit-learn · pandas · matplotlib · seaborn

## What I learned
- Simple models (Logistic Regression) can outperform complex ones on small datasets
- Feature importance reveals real-world medical patterns from raw data
- Categorical dtype bugs and how to debug them