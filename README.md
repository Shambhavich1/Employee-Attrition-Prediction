# Predicting Employee Attrition

A Machine Learning project that predicts the probability of employee attrition using employee-related information. The objective is to estimate the likelihood of an employee leaving an organization rather than simply classifying employees as Yes or No.

## Project Overview

Employee attrition is an important challenge for organizations. Understanding the factors associated with employees leaving can help organizations identify patterns and make better workforce-management decisions.

In this project, I developed and compared multiple machine learning models to predict employee attrition probabilities using the Kaggle Playground Series Season 6, Episode 12 dataset.

## Competition

[Kaggle – Playground Series S6E12](https://www.kaggle.com/competitions/playground-series-s6e12)

## Dataset

The project uses two datasets:
- `train.csv` – Contains employee features and the attrition target.
- `test.csv` – Contains employee features for which predictions are generated.

**Note:** The original datasets are not included in this repository because of their large file sizes. Download them directly from the Kaggle competition page and place them in the project directory before running the notebook.

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- CatBoost
- LightGBM
- Jupyter Notebook

## Project Workflow

1. **Data Loading:** Imported the training and testing datasets.
2. **Exploratory Data Analysis (EDA):** Explored feature distributions, categorical variables, and employee attrition patterns.
3. **Data Preprocessing:** Separated the target variable, employee IDs, numerical features, and categorical features.
4. **Model Development:** I Trained three machine learning models:
   - CatBoost Classifier
   - Logistic Regression
   - LightGBM Classifier
5. **Model Evaluation:** Compared the models using:
   - ROC-AUC
   - Log Loss
   - Brier Score
6. **Model Selection:** Selected CatBoost based on its validation performance.
7. **Final Predictions:** Trained the selected model on the complete training dataset and generated attrition probabilities for the test dataset.

## Model Performance

Validation results from the initial model comparison:

| Model | ROC-AUC |
|---|---:|
| CatBoost | 0.836026 |
| LightGBM | 0.835179 |
| Logistic Regression | 0.831362 |

CatBoost performed best among the three models on the validation dataset.

**Kaggle Public Score:** 0.83692

## Prediction Output

The final submission file contains two columns:

- `id` – Employee ID.
- `attrition` – Predicted probability of employee attrition (between 0 and 1).

## Author

Created as a machine learning project to explore employee attrition prediction using Python and machine learning techniques.
