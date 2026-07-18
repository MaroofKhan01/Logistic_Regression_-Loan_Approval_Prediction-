Loan Approval Prediction — Exploratory Data Analysis & Logistic Regression

Project Overview

This project analyzes a loan applicant dataset to identify key factors influencing loan approval decisions and builds a Logistic Regression classification model to predict loan approval outcomes. The workflow covers the complete data science pipeline: data loading, cleaning, exploratory data analysis (EDA), outlier treatment, feature engineering, model building, and evaluation.

Objective

To develop a machine learning model that predicts whether a loan application will be approved based on applicant attributes such as income, credit score, loan amount, and years of employment.

Dataset


Records: 2,000 loan applications
Features: name, city, income, credit_score, loan_amount, years_employed, points
Target Variable: loan_approved (Boolean: True/False)


Tools and Technologies


Language: Python
Libraries: Pandas, NumPy, Seaborn, Matplotlib, Scikit-learn
Environment: Google Colab / Jupyter Notebook


Project Workflow

1. Data Loading & Understanding


Loaded the dataset using Pandas
Reviewed shape, data types, and summary statistics


2. Data Cleaning


Checked for missing values (none found)
Identified categorical columns


3. Exploratory Data Analysis (EDA)


Visualized the distribution of the target variable (loan approval)
Analyzed the relationship between credit score and loan approval using box plots
Analyzed the relationship between years of employment and loan approval


4. Outlier Detection and Treatment


Detected outliers in numerical columns using the IQR (Interquartile Range) method
Treated outliers using capping techniques


5. Feature Engineering


Converted the target variable to numerical format (0/1)
Dropped non-predictive columns (name, city)


6. Feature Selection and Data Splitting


Separated independent variables (X) and dependent variable (y)
Split data into training (80%) and testing (20%) sets


7. Feature Scaling


Standardized numerical features using StandardScaler


8. Model Building


Trained a Logistic Regression classification model
Generated predictions on the test set


9. Model Evaluation


Generated and interpreted the confusion matrix
Plotted the ROC curve and calculated the AUC score


Results


AUC Score: ~0.95, indicating strong model performance in distinguishing between approved and rejected loan applications
Confusion matrix analysis showed a good balance between true positives and true negatives, reflecting reliable classification accuracy


Key Skills Demonstrated


Data Cleaning and Preprocessing
Exploratory Data Analysis (EDA)
Outlier Detection and Treatment (IQR Method)
Feature Engineering and Scaling
Predictive Modeling (Logistic Regression)
Model Evaluation (Confusion Matrix, ROC-AUC)
Data Visualization using Seaborn and Matplotlib


How to Run


Clone or download this repository
Install required libraries:


   pip install pandas numpy seaborn matplotlib scikit-learn


Open the notebook file in Jupyter Notebook or Google Colab
Run all cells sequentially


Author

Maroof Khan
Data Analyst 
