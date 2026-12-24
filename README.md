# CreditWise Loan System

## Overview
A machine learning project that predicts whether a loan application will be approved, based on the applicant's financial and personal details.

## Dataset
1,000 loan applications with 20 columns, including income, credit score, DTI ratio, savings and loan amount. The dataset is not included in this repository.

## Tools Used
Python, Jupyter lab, pandas, NumPy, Matplotlib, Seaborn, scikit-learn

## Steps
1. Filled in missing values
2. Explored the data with charts and a correlation heatmap
3. Encoded categorical columns
4. Split the data (80/20) and scaled the features
5. Trained Logistic Regression, KNN and Naive Bayes
6. Applied feature engineering and retrained the models

## Results

|        Model        | Accuracy | F1-score |
|                     |          |          |
| Logistic Regression |   87.5%  |   79.7%  |
| Naive Bayes         |   86.5%  |   77.7%  |
| KNN                 |   75.5%  |   55.9%  |

Logistic Regression performed best.

## How to Run
1. Place `loan_approval_data.csv` in the project folder.
2. Run `pip install -r requirements.txt`
3. Open `credit_wise.ipynb` and run all cells.