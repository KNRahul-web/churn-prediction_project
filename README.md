# Customer Churn Prediction

This project builds a **machine learning model to predict customer churn** using structured customer data.

## Project Structure

```
churn-prediction-project/
│
├── data/                   # Dataset 
├── notebooks/              # Jupyter notebooks (EDA, experiments)
│   └── customer_churn_prediction.ipynb
├── requirements.txt        # Python dependencies
├── .gitignore
└── README.md
```

## Model Overview
- Algorithm: Logistic Regression
- Preprocessing:
  - Missing value imputation
  - Scaling for numerical features
  - One-hot encoding for categorical features
- Explainability:
  - SHAP
  - ELI5

 

 ## Skills Demonstrated
- End-to-end machine learning pipeline design using scikit-learn
- Feature preprocessing with ColumnTransformer
  - Numerical feature scaling
  - Categorical feature encoding (One-Hot Encoding)
- Handling class imbalance using stratified sampling
- Model training and hyperparameter tuning with GridSearchCV
- Logistic Regression with regularization (L1 penalty)
- Model evaluation using classification metrics
- Explainable AI and model interpretability
  - Global feature importance using SHAP
  - Local and global explanations using also SHAP
- Working with transformed feature spaces and feature name extraction
- Clean and reproducible experimentation using Jupyter notebooks
