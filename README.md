Project Risk Prediction using Machine Learning

This project predicts software project risk levels (Low, Medium, High) using machine learning models. It includes data preprocessing, exploratory data analysis (EDA), feature engineering, model building, and model evaluation.

Project Structure
project/
│── project_risk_dataset_250.csv
│── eda.py
│── model_training.py
│── README.md
└── images/ (optional folder for saving plots)

1. Project Overview

Software projects often fail due to insufficient planning, team inexperience, budget issues, unclear requirements, and technical challenges.
This project analyzes multiple project-related features and predicts the risk category using several machine learning algorithms.

2. Data Preprocessing

Tasks performed:

Loaded the dataset

Checked missing values and duplicates

Created a new feature:
Budget_Per_Month = Project_Budget_USD / Estimated_Timeline_Months

Label Encoding for Risk_Level

One-Hot Encoding for:
Project_Type, Team_Experience_Level, Funding_Source

Feature Scaling using StandardScaler for numerical columns

3. Exploratory Data Analysis (EDA)

The EDA includes:

Categorical Visualizations

Count Plot for:
Project_Type, Team_Experience_Level, Funding_Source, Risk_Level

Numerical Visualizations

Histogram and KDE plots

Boxplots of numerical features grouped by Risk Level

Crosstabs of categorical vs Risk Level (stacked bar charts)

Correlation Analysis

Full correlation heatmap of numerical variables

4. Machine Learning Models Used

The following models were trained and compared:

Logistic Regression

K-Nearest Neighbors (KNN)

Decision Tree

Random Forest

Support Vector Machine (SVM)

5. Model Evaluation

The data was split using an 80–20 train-test ratio with stratification.
Each model was evaluated using:

Accuracy score

Classification Report

Confusion Matrix

The script automatically identifies and displays the best-performing model based on accuracy.

6. Best Model Output

The script prints:

Best model name

Overall accuracy

Detailed classification report

Confusion matrix