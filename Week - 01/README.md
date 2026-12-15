# Machine Learning – Week 01
## Sales Prediction Using Linear Regression

## Project Overview

This project focuses on implementing a Machine Learning model using **Linear Regression** to predict product sales based on the quantity of products sold and the discount offered.

The project uses the Sample Superstore dataset and applies basic Machine Learning concepts such as data loading, dataset exploration, feature selection, train-test splitting, model training, prediction, and model evaluation.

## Objectives

- Understand the fundamentals of Machine Learning.
- Load and explore a real-world dataset using Pandas.
- Identify input features and target variables.
- Split the dataset into training and testing sets.
- Build a Linear Regression model.
- Train the model using training data.
- Predict sales values using testing data.
- Evaluate model performance using MAE and R² Score.

## Dataset Information

**Dataset Name:** Sample - Superstore.csv

**Dataset Size:** 9,994 Rows and 21 Columns.

The dataset contains information about customer orders, products, sales, discounts, shipping, and profits.

### Dataset Features

| Column Name | Description |
|---|---|
| Row ID | Unique row identifier |
| Order ID | Unique order identifier |
| Order Date | Date of order |
| Ship Date | Shipping date |
| Ship Mode | Shipping method |
| Customer ID | Customer identifier |
| Customer Name | Customer name |
| Segment | Customer segment |
| Country | Country name |
| City | City name |
| State | State name |
| Postal Code | Postal code |
| Region | Sales region |
| Product ID | Product identifier |
| Category | Product category |
| Sub-Category | Product sub-category |
| Product Name | Product name |
| Sales | Sales amount |
| Quantity | Number of products sold |
| Discount | Discount offered |
| Profit | Profit amount |

## Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## Libraries Used

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error, r2_score
from sklearn.metrics import mean_absolute_error
```

## Project Workflow

### 1. Importing Libraries

Imported the required Python libraries for data manipulation, visualization, model building, and evaluation.

### 2. Loading the Dataset

Loaded the Sample Superstore CSV dataset using Pandas.

```python
df = pd.read_csv("Sample - Superstore.csv", encoding="latin1")
```

### 3. Data Exploration

Performed basic dataset exploration using:

- `df.head()` – Displays the first five rows.
- `df.shape` – Displays the number of rows and columns.
- `df.columns` – Displays all column names.
- `df.dtypes` – Displays the data types of columns.

### 4. Feature Selection

Selected two independent variables as input features.

**Input Features (X):**
- Quantity
- Discount

**Target Variable (y):**
- Sales

```python
X = df[['Quantity', 'Discount']]
y = df['Sales']
```

The model uses Quantity and Discount to predict Sales.

### 5. Train-Test Split

Split the dataset into training and testing data using Scikit-learn.

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)
```

- 80% – Training Data
- 20% – Testing Data
- Random State – 42

### 6. Model Creation

Created a Linear Regression model.

```python
model = LinearRegression()
```

### 7. Model Training

Trained the Linear Regression model using the training dataset.

```python
model.fit(X_train, y_train)
```

Also extracted the model intercept and coefficients.

### 8. Sales Prediction

Used the trained model to predict sales values from the testing dataset.

```python
y_pred = model.predict(X_test)
```

Compared actual sales values with predicted sales values.

### 9. Model Evaluation

Evaluated the model using the following metrics:

**Mean Absolute Error (MAE)**

Measures the average absolute difference between actual and predicted sales values. A lower MAE generally indicates better prediction accuracy.

**R² Score**

Measures how well the model explains the variation in the target variable. A score closer to 1 indicates a better fit.

```python
mae = mean_absolute_error(y_test, y_pred)
r2 = r2_score(y_test, y_pred)

print("Mean Absolute Error (MAE):", round(mae, 2))
print("R2 Score:", round(r2, 4))
```

## Machine Learning Algorithm

### Linear Regression

Linear Regression is a supervised Machine Learning algorithm used to predict continuous numerical values.

In this project, Linear Regression is used to predict product Sales based on:

- Quantity
- Discount

The model learns the relationship between the input features and the target variable during training.

## Project Structure

```text
ML-WEEK-01/
│
├── ML WEEK-01.ipynb
│
├── Sample - Superstore.csv
│
└── README.md
```

## How to Run This Project

**Step 1:** Clone this repository.

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 2:** Navigate to the project folder.

```bash
cd ML-WEEK-01
```

**Step 3:** Install the required libraries.

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
```

**Step 4:** Open Jupyter Notebook.

```bash
jupyter notebook
```

**Step 5:** Open `ML WEEK-01.ipynb`.

**Step 6:** Make sure the CSV dataset is in the same folder as the notebook.

**Step 7:** Run all notebook cells sequentially.

## Learning Outcomes

Through this project, I learned:

- Basics of Machine Learning.
- Dataset loading and exploration.
- Data handling using Pandas.
- Feature selection and target identification.
- Training and testing data splitting.
- Implementation of Linear Regression.
- Model training and prediction.
- Evaluation using MAE and R² Score.
- Working with Scikit-learn.

## Conclusion

This project demonstrates the basic implementation of a Linear Regression model using Python and Scikit-learn.

By using the Sample Superstore dataset, the model learns the relationship between Quantity, Discount, and Sales.

This project helped me understand the fundamental workflow of a Machine Learning project, from loading a dataset to training a model and evaluating its performance.

