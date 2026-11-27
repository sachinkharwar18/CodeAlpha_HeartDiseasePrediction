# Heart Disease Prediction Using Machine Learning

## Project Overview
This project uses Machine Learning classification algorithms to predict the presence of heart disease based on patient health attributes.

## Dataset
- Dataset: UCI Heart Disease Dataset
- Total Records: 303
- Input Features: 13
- Target: Heart Disease (0 = No Disease, 1 = Disease)

## Algorithms Implemented
1. Logistic Regression
2. Random Forest Classifier

## Model Performance

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 86.89% | 90.16% |
| Precision | 81.25% | 84.38% |
| Recall | 92.86% | 96.43% |
| F1 Score | 86.67% | 90.00% |
| ROC-AUC | 0.951 | 0.955 |

## Best Performing Model
Random Forest achieved better performance on the test dataset, with 90.16% accuracy and 0.955 ROC-AUC.

## Learning Outcomes
- Dataset loading and exploration
- Missing value handling
- Data preprocessing and feature scaling
- Train-test splitting
- Classification using Logistic Regression and Random Forest
- Model evaluation using accuracy, precision, recall and F1-score
- Confusion matrix and ROC curve visualization
- Model saving and loading using Joblib

## Future Improvements
- Hyperparameter tuning
- Cross-validation
- Testing additional ML algorithms
- Evaluating model performance on larger datasets

## Disclaimer
This project is developed for educational purposes only. It is not a medically validated diagnostic system and should not be used for clinical decisions.
