# CreditWise Loan System

An end-to-end machine learning project that predicts loan approval eligibility and assesses borrower credit risk using Python.

## Overview
Evaluating loan applications manually is slow and prone to inconsistency. **CreditWise Loan System** automates initial loan screening by analyzing applicant financial and demographic attributes to predict whether a loan should be approved or flagged for higher risk.

## Key Features
* **Data Preprocessing & Cleaning:** Handles missing values, encodes categorical variables, and scales numerical features.
* **Exploratory Data Analysis (EDA):** Visualizes relationships between income, credit history, loan amount, and approval outcomes.
* **Predictive Modeling:** Trains and evaluates classification models to predict loan approval status accurately.
* **Automated Eligibility Check:** Generates clear approval/rejection predictions on new applicant inputs.

## Tech Stack
* **Language:** Python
* **Environment:** Google Colab
* **Libraries:** Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn *(remove any you didn't use, or add others like XGBoost)*

## Dataset & Input Features
The model evaluates key applicant attributes such as:
* Applicant & Co-applicant Income
* Credit History / Credit Score
* Loan Amount & Loan Term
* Employment Status & Education
* Property Area / Existing Dependents

#Model Performance
* **Algorithm Used:** [e.g., Random Forest / Logistic Regression / XGBoost]
* **Accuracy:** [e.g., 84.5%]
* **Key Metrics:** [e.g., Precision, Recall, F1-Score, ROC-AUC]

# How to Run
1. Open the `.ipynb` notebook directly in **Google Colab** using the badge at the top of the notebook.
2. Upload the dataset file (if not loaded via URL) into the Colab session storage.
3. Run all cells sequentially (`Runtime > Run all`).
