
# California Housing Price Prediction System

## Overview

This project builds a regression-based machine learning model to predict median house prices in California using demographic and geographic features. The objective is to estimate housing prices accurately based on structured socio-economic data.

The system demonstrates end-to-end implementation of a regression pipeline, including preprocessing, feature engineering, model training, and evaluation.

---

## Problem Statement

Accurate house price estimation is critical for real estate valuation, investment planning, and market analysis. Manual pricing methods are often subjective and influenced by limited parameters.

This project develops a data-driven predictive model that estimates median housing prices using multiple input variables such as income levels, population statistics, and housing attributes.

---

## Dataset Description

The dataset includes aggregated housing data for California districts. Key features include:

* Median income
* House age
* Average number of rooms
* Average number of bedrooms
* Population
* Households
* Latitude and longitude
* Ocean proximity (categorical feature)

Target variable:

* Median house value (continuous numerical variable)

---

## System Architecture

Data Loading → Data Cleaning → Handling Missing Values → Feature Encoding → Feature Scaling → Model Training → Model Evaluation → Prediction

The pipeline ensures consistent preprocessing for both training and testing phases.

---

## Data Preprocessing

The following preprocessing steps were performed:

* Identified and handled missing values
* Encoded categorical feature (ocean proximity) using appropriate encoding techniques
* Split dataset into training and testing sets
* Standardized numerical features where required

Care was taken to avoid data leakage during transformation.

---

## Model Implementation

Primary model implemented:

* Linear Regression

Why Linear Regression?

* Interpretable coefficients
* Strong baseline model for regression tasks
* Efficient and computationally lightweight
* Useful for identifying feature relationships

---

## Model Performance

Training R² Score: 0.637
Testing R² Score: 0.631

The close train-test R² values indicate stable generalization with minimal overfitting.

Evaluation Metrics Used:

* R² Score
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)

---

## Key Observations

* Median income showed the strongest positive correlation with housing prices.
* Geographic features significantly influenced price distribution.
* Linear Regression captured major trends but struggled with nonlinear relationships.

The moderate R² score suggests that housing prices depend on complex nonlinear interactions not fully captured by a linear model.

---

## Tech Stack

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn

---

## Scalability & Improvements

To improve predictive performance:

* Apply Regularization (Ridge, Lasso)
* Implement Polynomial Regression
* Use ensemble methods (Random Forest, Gradient Boosting, XGBoost)
* Perform hyperparameter tuning
* Add feature interaction terms
* Deploy as REST API for real-time predictions

---

## Limitations

* Linear model assumes linear relationships
* Market conditions and external economic factors are not included
* Aggregated district-level data may reduce granularity

---

## Conclusion

This project demonstrates strong understanding of regression modeling, preprocessing structured datasets, evaluation using statistical metrics, and interpreting model performance.

It reflects the ability to build end-to-end predictive systems and critically analyze model limitations in real-world applications.

