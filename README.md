# Income Prediction Using Census Data

This project predicts whether an individual earns more than $50K annually using demographic and employment information from the U.S. Census dataset.

The objective is to build and compare classification models to identify income patterns and improve predictive performance.

---

## Problem Statement

Organizations and policymakers often need to understand income distribution to make informed decisions. This project applies machine learning techniques to classify individuals into income categories based on personal and employment characteristics.

---

## Dataset

Adult Census Income Dataset

Source:
https://www.kaggle.com/datasets/uciml/adult-census-income

Dataset contains:

- Age
- Education
- Occupation
- Workclass
- Marital Status
- Hours per Week
- Capital Gain / Loss
- Income Category

---

## Project Workflow

1) Data Cleaning  
2) Handling Missing Values  
3) Feature Encoding  
4) Feature Scaling  
5) Model Training  
6) Model Comparison  
7) Model Evaluation  

---

## Models Used

- Logistic Regression  
- Random Forest Classifier  

---

## Model Performance

Logistic Regression Accuracy: **0.848**

Random Forest Accuracy: **0.857**

Final Model Selected:

**Random Forest Classifier**

---

## Key Insights

- Education level strongly influences income prediction  
- Working hours per week significantly impacts income category  
- Occupation and marital status are important predictors  
- Random Forest performed better than Logistic Regression in capturing non-linear relationships  

---

## Features Used

- Age  
- Education  
- Occupation  
- Workclass  
- Hours per Week  
- Capital Gain  
- Capital Loss  

---

## Technologies Used

- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib  
- Seaborn  

---

## Project Structure

---

## Result

The Random Forest model achieved **85.7% accuracy** in predicting income categories.

---

## Future Improvements

- Hyperparameter tuning  
- Cross-validation  
- Model deployment  
- Feature importance analysis  