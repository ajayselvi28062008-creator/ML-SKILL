# Week 2 – Customer Churn Prediction Using Logistic Regression

## Project Overview

This project implements a Machine Learning model using Logistic Regression to predict whether a customer will leave a company (Churn) or continue using its services.

The model uses customer information such as tenure, Monthly Charges, Total Charges, Contract and Internet Service to predict customer churn.

## Objective

To build a Logistic Regression model that predicts customer churn using the Telco Customer Churn dataset.

## Dataset Details

- **Dataset Name:** Telco Customer Churn
- **File Name:** WA_Fn-UseC_-Telco-Customer-Churn.csv
- **Source:** Kaggle
- **Dataset Link:** https://www.kaggle.com/datasets/blastchar/telco-customer-churn

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn

## Machine Learning Algorithm

**Logistic Regression**

Logistic Regression is a supervised Machine Learning algorithm used for classification problems. It predicts whether a customer will churn or stay.

## Input Features

The following features are used to train the model:

1. Tenure
2. Monthly Charges
3. Total Charges
4. Contract
5. Internet Service

## Target Variable

- **Churn:** Yes / No

## Project Implementation

The following steps are performed in this project:

1. Import the required Python libraries.
2. Load the Telco Customer Churn dataset.
3. Display the first five records.
4. Check dataset information and missing values.
5. Select suitable input features and target variable.
6. Handle missing values.
7. Convert categorical data into numerical values using One-Hot Encoding.
8. Split the dataset into 80% training data and 20% testing data.
9. Train the Logistic Regression model.
10. Predict customer churn values.
11. Calculate model accuracy.
12. Display the confusion matrix and classification report.

## Model Evaluation

The model performance is evaluated using:

- Accuracy Score
- Confusion Matrix
- Classification Report

## Expected Output

- First five rows of the dataset.
- Preprocessed dataset.
- Training and testing data details.
- Predicted customer churn values.
- Model accuracy.
- Confusion matrix.
- Classification report.

## How to Run the Project

1. Download the dataset from Kaggle.
2. Open Jupyter Notebook.
3. Place the CSV dataset in the same folder as the notebook.
4. Open `Week2_Customer_Churn_Prediction.ipynb`.
5. Install the required libraries if necessary:

```python
pip install pandas numpy scikit-learn
```

6. Run all the notebook cells.
7. View the predicted values and model evaluation results.

## Conclusion

In this project, Logistic Regression is used to predict customer churn based on customer service information. The model is trained using training data and evaluated using testing data. This project helps understand the basic implementation of supervised Machine Learning and classification.

## Repository Information

- **Repository Name:** ML-Skill
- **Folder Name:** Week-2-Customer-Churn-Prediction
- **Notebook:** Week2_Customer_Churn_Prediction.ipynb
- **Documentation:** README.md


