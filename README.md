# Customer Churn Prediction Using Machine Learning

## Project Overview

Customer churn is one of the most important business challenges for subscription-based companies. This project focuses on predicting whether a telecom customer is likely to discontinue services (churn) using Machine Learning techniques.

The project follows a complete machine learning workflow including data preprocessing, exploratory data analysis (EDA), feature engineering, model training, evaluation, and model serialization.

---

## Problem Statement

The objective is to build a classification model that can accurately predict customer churn based on customer demographics, account information, and subscribed services.

Early identification of customers at risk of leaving can help organizations improve customer retention and reduce revenue loss.

---

## Dataset

**Dataset:** Telco Customer Churn Dataset

The dataset contains customer information such as:

* Demographic details
* Contract information
* Billing details
* Service subscriptions
* Churn status

Target Variable:

* `Churn`

  * Yes → Customer left the service
  * No → Customer retained the service

---

## Project Workflow

### 1. Data Preprocessing

* Handling missing values
* Data type conversion
* Feature encoding
* Data cleaning

### 2. Exploratory Data Analysis (EDA)

* Churn distribution analysis
* Service usage analysis
* Customer behavior analysis
* Correlation analysis

### 3. Feature Engineering

* Encoding categorical variables
* Preparing data for machine learning models

### 4. Model Development

The following machine learning models were implemented and evaluated:

* Decision Tree Classifier
* Random Forest Classifier
* XGBoost Classifier

### 5. Model Evaluation

Models were evaluated using:

* Accuracy Score
* Precision
* Recall
* F1 Score
* Cross Validation

### 6. Model Serialization

The final trained model and encoders were saved using Pickle for future inference and deployment.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* XGBoost
* Pickle
* Jupyter Notebook

---

## Results

* Random Forest achieved approximately **84% Cross-Validation Accuracy**
* XGBoost achieved approximately **83% Cross-Validation Accuracy**
* Final model demonstrated strong performance in predicting customer churn

---

## Future Improvements

* Hyperparameter Tuning using GridSearchCV
* Stratified K-Fold Cross Validation
* Class Imbalance Experiments
* Additional Classification Models
* Model Deployment using Streamlit or Flask

---

## Repository Structure

```text
Customer-Churn-Prediction/
│
├── Customer_Churn_Prediction_Using_ML.ipynb
├── Customer Churn model.pkl
├── encoders.pkl
├── requirements.txt
└── README.md
```

---

## Author

Krishna Vamsi

Machine Learning | Data Engineering | Azure Data Engineering
