# Project Overview
This project builds a **machine learning pipeline** to predict diseases based on patient features using **classification models, resampling techniques, and cross‑validation.** It is fully implemented in **Databricks**using **PySpark/Python**, making it scalable and cloud‑ready.

# Predictions
This ML pipeline can:
- Take **user symptoms/inputs**
- Predict the **most likely disease**
- Display **model confidence/probability**
-  Support multiple disease classes

# Project Overview
The goal of this project is to develop a **robust disease prediction model** using a structured medical dataset. \
The workflow includes:
- Data ingestion from Databricks Volumes
- Exploratory data analysis & class distribution visualization
- Handling imbalanced datasets with RandomOverSampler
- Label encoding for categorical features
- Training multiple machine learning models
- Evaluating models using Stratified K‑Fold cross-validation
- Confusion matrix heatmap visualizations for deeper insights


# Workflow
 **1. Load dataset** - improved_disease_dataset.csv from Databricks volume
 
**2. Proprocess data** - improved_disease_dataset.csv from Databricks volume

**3. Train + Compare models** - *Decision Tree, Random Forest, SVM, Logistic Regression (with GridSearch)*

**4. Evaluate results** - Cross‑validation accuracy + confusion matrix heatmaps

# Key Highlights
- Balanced all disease classes using oversampling
- SVM & Random Forest achieved strong performance
- Logistic Regression tuned using GridSearchCV
- Clear visual insights using seaborn/matplotlib

# Tech Stack Used
- Python (NumPy, Pandas)
- Scikit-Learn
- Seaborn & Matplotlib
- Imbalanced-Learn
- Databricks Notebooks

