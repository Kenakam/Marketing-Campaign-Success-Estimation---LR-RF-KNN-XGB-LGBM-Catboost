# Marketing Campaign Success Estimation

## 📌 Project Overview
This repository contains a comprehensive Jupyter Notebook (`Classification LR + RF + KNN + XGB + LGBM + Catboost.ipynb`) that demonstrates an end-to-end classification workflow for predicting the success of a marketing campaign. Using customer demographic and behavioral data—such as age, job, and account balance—the project aims to identify which customers are most likely to respond positively to a campaign ("yes" vs "no").

The project evaluates a broad range of classification algorithms, from traditional linear models to advanced gradient-boosted decision trees, to determine the most effective approach for customer response prediction.

## 🛠️ Project Workflow
The notebook follows a structured end-to-end data science pipeline:

1.  **Library Integration**:
    * Loading essential data science and machine learning libraries including Scikit-Learn, XGBoost, LightGBM, CatBoost, and Optuna.
2.  **Data Exploration & Cleaning**:
    * Performing descriptive statistical analysis on the dataset.
    * Dropping unnecessary columns (e.g., ID) to streamline the model.
    * Encoding the target variable (result) from categorical to numerical format.
    * Verifying and handling missing values.
3.  **Feature Engineering**:
    * Creating new variables, such as `age_group`, to capture more granular customer insights.
4.  **Multicollinearity Analysis**:
    * Using Variance Inflation Factor (VIF) to detect and remove highly correlated features, ensuring model stability.
5.  **Data Preprocessing**:
    * **Encoding**: Applying `LabelEncoder` for categorical variables.
    * **Scaling**: Using `StandardScaler` to normalize numerical features for distance-based algorithms.
6.  **Modeling & Optimization**:
    * **Baseline Models**: Implementing Logistic Regression and K-Nearest Neighbors (KNN).
    * **Ensemble & Boosting**: Training Random Forest, XGBoost, LightGBM, and CatBoost models.
    * **Hyperparameter Tuning**: Utilizing Optuna to optimize model parameters for peak performance.
7.  **Model Evaluation**:
    * Comparing results using Confusion Matrices and Classification Reports (Precision, Recall).
    * Calculating ROC-AUC and Gini coefficients.

## ⚠️ Methodology & Computational Constraints
* **Task-Related Thresholds**: Some thresholds and parameters used in this notebook (such as specific VIF cut-off points or feature selection criteria) were determined by specific task requirements provided during the exercise.
* **Industrial Standards**: These parameters may differ from standard industry "best practices" depending on the unique goals of the marketing analysis.
* **Hardware Limitations**: Because the tree-based models (Random Forest, XGBoost, etc.) were carried out on a local machine, model performances may be "not ideal" as there were not enough computational resources for exhaustive iterations or deep-grid searches.

## 💻 Technologies Used
* **Python 3.x**
* **Data Analysis**: Pandas, NumPy
* **Visualization**: Matplotlib, Seaborn
* **Machine Learning**: Scikit-Learn, XGBoost, LightGBM, CatBoost
* **Optimization**: Optuna
* **Explainability**: SHAP (SHAPley Additive exPlanations)

## 🚀 How to Use
1. Ensure you have the dataset file (`marketing.csv`) in the same directory as the notebook.
2. Install the required dependencies:
   ```bash
   pip install pandas numpy seaborn matplotlib scikit-learn optuna xgboost lightgbm catboost shap
   ```
3. Run the notebook using Jupyter Lab, Jupyter Notebook, or VS Code.

---
*Created as part of a professional development exercise in Marketing Analytics.*
