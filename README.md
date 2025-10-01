# Telco-Customer-Churn-Prediction

#Project Overview
This project focuses on predicting customer churn for a telecommunications company using machine learning. Customer churn refers to customers leaving or discontinuing their services. Accurately predicting churn allows companies to implement retention strategies to reduce losses.

We use the Telco Customer Churn dataset and implement a Random Forest Classifier with preprocessing, feature engineering, and handling of imbalanced data using SMOTE. The project includes extensive exploratory data analysis (EDA) and data cleaning steps.

#Dataset

The dataset used in this project is available on Kaggle: Telco Customer Churn
.

Number of Rows: ~7,000

Number of Columns: 21

Features: Demographic information, services subscribed, billing information, and churn status.

#Target variable:
Churn_Yes – indicates if a customer churned (1) or not (0).

#Project Structure

Data Loading: Download and load the dataset using kagglehub.

#Data Cleaning: Handle missing values, drop duplicates, and convert columns to appropriate types.

Exploratory Data Analysis (EDA):

Distribution plots for numerical features

Count plots for categorical features

Correlation analysis and heatmaps

Feature Engineering:

One-hot encoding for categorical variables

Remove highly correlated features

Data Splitting & Balancing:

Train-test split (80%-20%)

Handle class imbalance using SMOTE

#Modeling:

Train a Random Forest Classifier

Evaluate model performance using accuracy, confusion matrix, classification report, ROC curves

Visualization:

Feature distributions

Churn vs feature count plots

#Installation

Clone the repository and install the required dependencies:

git clone <repository_url>
cd telco-churn-prediction
pip install -r requirements.txt

Correlation heatmaps

Confusion matrix
