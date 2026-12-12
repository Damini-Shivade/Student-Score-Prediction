# Student Score Prediction using Multiple Linear Regression

## Overview
A Machine Learning project that predicts student exam scores using Multiple Linear Regression based on study hours, attendance percentage, previous academic scores, and sleep hours.

## Technologies Used
- Python
- Pandas
- Scikit-learn

## Features
- Dataset loading and exploration
- Missing value detection and handling using median imputation
- Feature scaling using StandardScaler
- Train-test splitting
- Multiple Linear Regression model training
- Exam score prediction
- Model evaluation using MAE, MSE, RMSE, and R² Score

## Input Features
- Hours Studied
- Attendance Percentage
- Previous Score
- Sleep Hours

## Target Variable
- Exam Score

## Model Evaluation
| Metric | Result |
|---|---:|
| MAE | 0.7047 |
| MSE | 1.4052 |
| RMSE | 1.1854 |
| R² Score | 0.9932 |

*Results are based on the current train-test split and should be validated on additional unseen data.*

## How to Run

1. Clone this repository.
2. Install dependencies:

   `pip install -r requirements.txt`

3. Run the Python file:

   `python student_score_prediction.py`

## Learning Outcomes
- Understanding Multiple Linear Regression
- Data preprocessing and feature scaling
- Training and testing ML models
- Evaluating regression models using performance metrics
