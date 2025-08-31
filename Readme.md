# Health-Insurance-Premium-Price-Prediction
### 📌 Project Overview

This project aims to predict health insurance premiums based on customer attributes such as age, gender, BMI, smoking habits, and number of dependents. The workflow includes data cleaning, exploratory data analysis (EDA), feature engineering, model building, and evaluation.

By automating premium estimation, insurance companies can set fair prices and customers can get an idea of their expected costs.

### 🚀 Features

Data Cleaning (handling missing values, correcting data types, removing outliers)

Exploratory Data Analysis (visualizing relationships between features & premium amount)

Feature Engineering (encoding categorical variables, scaling)

Model Training (Regression models & evaluation metrics like RMSE, MAE, R²)

Saving Trained Model for deployment (joblib)

Screenshot of model usage included

### 🛠️ Tech Stack

Python (Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn)

Jupyter Notebook

Joblib for saving model

Git/GitHub for version control

### 📊 Exploratory Data Analysis (EDA)

Some of the insights found during analysis:

Smokers pay significantly higher premiums compared to non-smokers.

BMI has a strong correlation with insurance charges.

Age is positively correlated with premium amount.

Gender has relatively less influence compared to smoking & BMI.

### 🧠 Machine Learning Models Tried

Linear Regression

Decision Tree Regressor

Random Forest Regressor

Gradient Boosting Regressor

Best performing model: Random Forest Regressor (highest R² score).

📸 Model Screenshot

Below is a screenshot of the model file:


![Health Screenshot](health.png)


### 🎯 Future Improvements

Deploy the model using Flask/Streamlit for a web application.

Add hyperparameter tuning with GridSearchCV/Optuna.

Collect more real-world insurance datasets for better generalization.
