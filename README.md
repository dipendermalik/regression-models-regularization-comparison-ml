# Regression Models Comparison: Linear, Ridge, Lasso, and ElasticNet

## Overview
This project demonstrates the implementation and comparison of multiple regression techniques including:

- Linear Regression  
- Ridge Regression (L2 Regularization)  
- Lasso Regression (L1 Regularization)  
- ElasticNet Regression (Combination of L1 and L2)  

The objective is to understand how regularization helps in reducing overfitting, improving model generalization, and performing feature selection.

---

## Key Concepts Covered

### 1. Linear Regression
Linear Regression models the relationship between independent variables and the target variable by minimizing the Mean Squared Error (MSE):

- Sensitive to overfitting when features are highly correlated  
- No penalty on coefficients  
- Baseline model for comparison  

---

### 2. Ridge Regression (L2 Regularization)
Ridge Regression adds a penalty on the squared magnitude of coefficients:

- Helps reduce overfitting  
- Shrinks coefficients but does not eliminate them  
- Useful when all features contribute to prediction  

---

### 3. Lasso Regression (L1 Regularization)
Lasso introduces a penalty on the absolute values of coefficients:

- Performs feature selection  
- Some coefficients shrink exactly to zero  
- Helps in simplifying the model  

---

### 4. ElasticNet Regression
ElasticNet combines both L1 and L2 regularization:

- Balances feature selection and coefficient shrinkage  
- Useful when dealing with multicollinearity  
- Controlled via hyperparameters  

---

## Cross Validation Techniques

### K-Fold Cross Validation
- Dataset is split into K subsets  
- Model is trained K times using different validation folds  
- Final performance is averaged across folds  

### Stratified K-Fold
- Maintains class distribution across folds  

### Leave-One-Out CV (LOOCV)
- Uses one observation as validation at a time  
- Computationally expensive  

### Time Series CV
- Used for sequential data  
- Training happens on past data, validation on future  

---

## Project Workflow

1. Data preprocessing  
2. Train-test split  
3. Model training:
   - Linear Regression  
   - Ridge & RidgeCV  
   - Lasso & LassoCV  
   - ElasticNet & ElasticNetCV  
4. Model evaluation using:
   - MAE  
   - MSE  
   - RMSE  
   - R²  
   - Adjusted R²  
5. Visualization:
   - Actual vs Predicted plots  
   - Model comparison  
6. Equation extraction for interpretability  

---

## Model Evaluation Metrics

- **MAE (Mean Absolute Error):** Average absolute difference between actual and predicted  
- **MSE (Mean Squared Error):** Penalizes large errors  
- **RMSE:** Square root of MSE for interpretability  
- **R² Score:** Variance explained by model  
- **Adjusted R²:** Adjusted for number of features  

---

## Visualization

The project includes:

- Side-by-side comparison plots for all models  
- 45-degree reference line for perfect predictions  
- Model-wise performance metrics displayed on plots  

---

## Model Equations

Each model’s equation is extracted in the form:

y = intercept + (coef1 * feature1) + (coef2 * feature2) + ...

