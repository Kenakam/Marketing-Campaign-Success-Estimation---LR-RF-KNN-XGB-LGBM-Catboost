Marketing Campaign Success Estimation

📌 Project Overview

This repository contains a comprehensive Jupyter Notebook (Classification LR + RF + KNN + XGB + LGBM + Catboost.ipynb) that demonstrates an end-to-end classification workflow for predicting the success of a marketing campaign. Using customer demographic and behavioral data (such as age, job, and account balance), the project aims to identify which customers are most likely to respond positively to a campaign ("yes" vs "no").
The project evaluates a broad range of classification algorithms—from traditional linear models to advanced gradient-boosted decision trees—to determine the most effective approach for customer response prediction.

🛠️ Project Workflow

Library Integration: Loading essential data science and machine learning libraries including scikit-learn, XGBoost, LightGBM, CatBoost, and Optuna.
Data Exploration & Cleaning:
Performing descriptive statistical analysis on the dataset.
Dropping unnecessary columns (e.g., ID) to streamline the model.
Encoding the target variable (result) from categorical to numerical format.
Verifying and handling missing values.
Feature Engineering: Creating new variables, such as age_group, to capture more granular customer insights.
Multicollinearity Analysis: Using Variance Inflation Factor (VIF) to detect and remove highly correlated features, ensuring model stability.

Data Preprocessing:

Applying LabelEncoder for categorical variables.
Using StandardScaler to normalize numerical features for distance-based algorithms.

Modeling & Optimization:

Baseline Models: Implementing Logistic Regression and K-Nearest Neighbors (KNN).
Ensemble & Boosting: Training Random Forest, XGBoost, LightGBM, and CatBoost models.
Hyperparameter Tuning: Utilizing Optuna to optimize model parameters for peak performance.
Model Evaluation: Comparing results using Confusion Matrices, Classification Reports (Precision, Recall), and calculating ROC-AUC and Gini coefficients.

⚠️ Methodology & Computational Constraints

Task-Related Thresholds: Please note that some thresholds and parameters used in this notebook (such as specific VIF cut-off points or feature selection criteria) were determined by specific task requirements provided during the exercise. These may differ from standard industry "best practices" depending on the unique goals of the marketing analysis.
Hardware Limitations: Because the tree-based models (Random Forest, XGBoost, etc.) were carried out on a local machine, model performances may be "not ideal" as I did not have enough computational resources to perform exhaustive iterations or deep-grid searches.

💻 Technologies Used

Python 3.x
Data Analysis: Pandas, NumPy
Visualization: Matplotlib, Seaborn
Machine Learning: Scikit-Learn, XGBoost, LightGBM, CatBoost
Optimization: Optuna
Explainability: SHAP (SHAPley Additive exPlanations)

🚀 How to Use

Ensure you have the dataset file (marketing.csv) in the same directory as the notebook.
Install the required dependencies:
Bash
pip install pandas numpy seaborn matplotlib scikit-learn optuna xgboost lightgbm catboost shap
Run the notebook using Jupyter Lab, Jupyter Notebook, or VS Code.
Created as part of a professional development exercise in Marketing Analytics.
