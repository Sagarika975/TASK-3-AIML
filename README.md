📘 Linear Regression on Titanic Dataset
Task 3 – Machine Learning Internship Project

This project demonstrates Simple & Multiple Linear Regression using the Titanic dataset.
The objective is to understand how different passenger features influence the Fare variable and to evaluate the performance of a regression model.

🔍 Objective

Implement and understand simple & multiple linear regression.

Train a model to predict Fare based on passenger attributes.

Evaluate model performance using standard regression metrics.

Visualize the regression output.

📂 Dataset

The project uses the file:
Titanic-Dataset (1).csv

Key features used:

Pclass – Passenger class

Age – Age of the passenger

SibSp – Number of siblings/spouses aboard

Parch – Number of parents/children aboard

Fare – Ticket fare (Target Variable)

🛠️ Technologies & Tools

Python

Pandas – Data loading & preprocessing

Scikit-learn – Regression model & metrics

Matplotlib – Data visualization

NumPy

📌 Steps Performed
1️⃣ Importing and Preprocessing Data

Load the dataset using Pandas.

Remove rows with missing values.

Select relevant numerical features for regression.

2️⃣ Train–Test Split

Split dataset into 80% training and 20% testing.

3️⃣ Model Training

Apply Linear Regression using sklearn.linear_model.LinearRegression.

Extract feature coefficients to understand feature impact.

4️⃣ Model Evaluation

Metrics calculated:

MAE – Mean Absolute Error

MSE – Mean Squared Error

RMSE – Root Mean Squared Error

R² Score – Goodness of fit

5️⃣ Visualization

Scatter plot comparing actual vs predicted Fare values based on Pclass.

📈 Output

The notebook provides:

Model coefficients

Error metrics

Regression visualization

Interpretation-ready results

📦 File Included

📄 Titanic_Linear_Regression_Notebook.ipynb
Contains the complete Python workflow.

🧠 Key Learning Outcomes

How to implement linear regression in Python.

How feature selection influences prediction quality.

How to evaluate regression models.

How to interpret coefficients and visual results.

🙌 Author

Data Analyst Intern – Linear Regression Task
Prepared by: Sagarika Dondapati (or add your name)
