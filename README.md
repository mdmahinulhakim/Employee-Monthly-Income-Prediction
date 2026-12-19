# Employee Monthly Income Prediction Using Predictive Analytics

## Project Overview

This project predicts employee monthly income using machine learning techniques based on factors such as job level, job role, working experience and years at the company. The objective is to develop a reliable regression model that supports HR decision-making.

## Dataset

- Source: IBM HR Analytics Employee Attrition & Performance
- Records: 1,470
- Original columns: 35
- Target variable: `MonthlyIncome`
- Problem type: Regression
- Train-test split: 70:30

[View dataset on Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)

## Methodology

- Data cleaning and preprocessing
- Exploratory data analysis
- Feature selection using Pearson correlation and Random Forest importance
- Model training and comparison
- Hyperparameter tuning using GridSearchCV
- Five-fold cross-validation
- Model evaluation

## Model Performance

| Model | CV R² | Test R² |
|---|---:|---:|
| Linear Regression | 0.9442 | 0.9338 |
| Decision Tree | 0.9548 | 0.9379 |
| Random Forest | 0.9574 | 0.9414 |
| SVR | 0.9350 | 0.9299 |

Decision Tree, Random Forest and SVR results are shown after optimization. CV R² is the mean five-fold validation score on the training data, while test R² is calculated on the held-out test set.

## Best Model: Random Forest

| Metric | Result |
|---|---:|
| MAE | 803.92 |
| MAPE | 16.07% |
| MSE | 1,184,418.25 |
| RMSE | 1,088.31 |
| R² | 0.9414 |

## Business Insights

- Job level is the strongest predictor of monthly income.
- Employees with greater working experience generally earn more.
- Predictions can support recruitment, salary reviews and employee replacement planning.

## How to Run

1. Download the notebook and CSV dataset.
2. Open the notebook in Google Colab.
3. Upload the CSV dataset.
4. Select Runtime > Run all.

## Limitations

The dataset is fictional, and predictions may not reflect current market salaries. Predictions should support management decisions rather than replace human judgment.
