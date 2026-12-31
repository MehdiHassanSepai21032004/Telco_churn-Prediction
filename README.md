**📊 Telco Customer Churn Prediction Using Machine Learning**

📌 Project Overview

Customer churn is one of the major challenges faced by telecommunications companies. Losing customers directly affects business revenue, customer retention, and long-term growth.

This project focuses on analysing customer data and developing machine learning classification models to predict whether a customer is likely to leave a telecommunications service.

The project uses the Telco Customer Churn dataset and implements two supervised machine learning algorithms:

Logistic Regression

Random Forest Classifier

The models are evaluated using accuracy scores and confusion matrices to understand their classification performance.

🎯 Project Objectives

Analyse customer information and identify patterns associated with customer churn.

Perform exploratory data analysis (EDA) and data visualisation.

Preprocess customer data and convert categorical variables into numerical features.

Develop machine learning classification models.

Predict customer churn using Logistic Regression and Random Forest.

Evaluate and compare model performance.

📂 Dataset Description

Dataset: WA_Fn-UseC_-Telco-Customer-Churn.csv

The dataset contains customer demographic information, subscribed services, account details, and churn status.

Dataset information

Description

Total records

7,043

Total features

21

Target variable

Churn

Classification type

Binary classification

Numerical variables

Tenure, MonthlyCharges, TotalCharges

Categorical variables

Customer demographics, services and billing information

Important Features

Feature

Description

customerID

Unique customer identifier

gender

Customer gender

SeniorCitizen

Whether the customer is a senior citizen

Partner

Whether the customer has a partner

Dependents

Whether the customer has dependents

tenure

Number of months the customer has stayed

InternetService

Type of internet service

Contract

Customer contract type

MonthlyCharges

Monthly subscription charges

TotalCharges

Total amount charged

PaymentMethod

Customer payment method

Churn

Whether the customer left the company

Target variable:

Yes: Customer has discontinued the service.

No: Customer has continued the service.

🛠️ Technologies and Libraries

The project is developed using Python and the following libraries:

Python: Programming language

Pandas: Data manipulation and analysis

Matplotlib: Data visualisation

Seaborn: Statistical data visualisation

Scikit-learn: Machine learning and model evaluation

🔬 Project Workflow

The project follows these major steps:

1. Data Loading

Import the dataset using Pandas and inspect the initial records.

2. Exploratory Data Analysis (EDA)

Explore the dataset and visualise relationships between numerical variables using Seaborn pair plots.

3. Data Preprocessing

Separate independent variables (X) and dependent variable (y).

Remove the customerID column because it is a unique identifier.

Convert categorical variables into numerical representations using one-hot encoding.

Handle missing or invalid values where necessary.

4. Train-Test Splitting

Divide the dataset into training and testing subsets.

Training data: 80%

Testing data: 20%

Random state: 42

5. Model Development

A. Logistic Regression

Logistic Regression is implemented as a supervised classification algorithm to predict customer churn.

B. Random Forest Classifier

Random Forest is implemented as an ensemble learning algorithm that combines multiple decision trees to perform classification.

Model parameters:

Number of estimators: 100

Random state: 42

6. Model Evaluation

Both models are evaluated using:

Accuracy Score

Confusion Matrix

Heatmap Visualisation

The confusion matrix helps identify correctly and incorrectly classified churn and non-churn customers.

📈 Machine Learning Algorithms

Algorithm

Type

Purpose

Logistic Regression

Linear classification

Predict customer churn

Random Forest

Ensemble classification

Predict customer churn using multiple decision trees

📊 Results and Evaluation

The project evaluates both classification models using test data.

The accuracy scores and confusion matrices are generated after model training.

Evaluation metric

Logistic Regression

Random Forest

Accuracy

Generated during execution

Generated during execution

Confusion Matrix

Generated during execution

Generated during execution

Note: Actual model performance values will be added after executing the final preprocessing and model evaluation workflow.

💻 Installation and Setup

Step 1: Clone the Repository

git clone https://github.com/your-username/telco-customer-churn-prediction.git

Step 2: Navigate to the Project Directory

cd telco-customer-churn-prediction

Step 3: Install Required Libraries

pip install pandas numpy matplotlib seaborn scikit-learn jupyter

Step 4: Run the Project

Launch Jupyter Notebook:

jupyter notebook

Open the project notebook and execute the cells sequentially.

Ensure the dataset is available at the location specified in your Python code.

📁 Suggested Repository Structure

Telco-Customer-Churn-Prediction/
│
├── dataset/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
│
├── notebooks/
│   └── Telco_Customer_Churn_Prediction.ipynb
│
├── README.md
│
└── requirements.txt

🚀 Future Improvements

Perform advanced exploratory data analysis.

Apply feature scaling and feature selection.

Handle class imbalance using suitable techniques.

Evaluate models using precision, recall, F1-score and ROC-AUC.

Perform hyperparameter tuning.

Implement additional classification algorithms such as Decision Tree, Support Vector Machine, XGBoost and Gradient Boosting.

Develop an interactive customer churn prediction dashboard using Streamlit.
