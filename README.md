# House Price Prediction - Advanced Regression Analysis

## Project Overview
This project focuses on predicting residential house prices using advanced regression techniques. It utilizes a comprehensive dataset with 81 features (including technical parameters, location, and quality ratings). The project covers the entire Data Science lifecycle: from Exploratory Data Analysis (EDA) and rigorous preprocessing to model optimization.

## Key Technical Features
* **Advanced Preprocessing:** * Automated handling of missing values (median imputation for numerical data, mode for categorical).
    * Statistical outlier detection and removal using the **Z-score (3σ rule)**.
    * Feature scaling with `StandardScaler`.
* **Feature Engineering:** Implementation of **One-Hot Encoding** for categorical variables to ensure model compatibility.
* **Modeling & Comparison:** Benchmarking three different regression algorithms:
    * **Random Forest Regressor** (Ensemble)
    * **XGBoost** (Gradient Boosting)
    * **SVR** (Support Vector Regression)
* **Hyperparameter Tuning:** Utilizing **GridSearchCV** with 5-fold cross-validation to maximize model performance.
* **Evaluation & Visualization:** Feature importance analysis, residual plots, and learning curves to monitor for overfitting.

## Technology Stack
* **Language:** Python
* **Data Libraries:** Pandas, NumPy, SciPy.
* **Machine Learning:** Scikit-learn, XGBoost.
* **Visualization:** Matplotlib, Seaborn.

## Getting Started
1. Clone the repository.
2. Install dependencies: `pip install -r requirements.txt`
3. Open `notebooks/house_price_prediction.ipynb` in Jupyter Notebook or Google Colab to see the analysis.