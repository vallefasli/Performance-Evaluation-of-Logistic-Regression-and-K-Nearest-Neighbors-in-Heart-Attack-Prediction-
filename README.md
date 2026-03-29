# Heart Attack Prediction: KNN vs. Logistic Regression

This study explores predicting heart attack outcomes using two machine learning algorithms: K-Nearest Neighbors (KNN) and Logistic Regression. The project evaluates which model more effectively identifies positive heart attack cases based on specific clinical indicators.

## Project Overview
The analysis uses a dataset of 900 clinical samples. Due to their strong clinical link to heart attack diagnosis, Troponin and CK-MB were selected as the primary features for model training. The study involves data preprocessing, feature scaling, and a comparative performance evaluation.

## Key Findings
* Model Performance: KNN achieved higher F1-scores (0.84-0.87) compared to Logistic Regression (0.72-0.81).
* Predictive Accuracy: KNN showed a better overall balance in predictions for both positive and negative heart attack cases.
* Feature Importance: The study confirms that Troponin and CK-MB levels are highly effective indicators for classification.
* Optimization: Model accuracy was significantly influenced by hyperparameter tuning (for KNN) and the handling of outliers (for Logistic Regression).

## Technical Summary
The analysis was performed using Python in Jupyter Notebooks with the following libraries:
* Pandas: For data loading and preprocessing.
* Scikit-Learn: For implementing the KNN and Logistic Regression classifiers, as well as feature scaling.
* Matplotlib: For visualizing model performance and data distribution.

## Repository Contents
* KNN_HeartAttack.ipynb: Implementation of the K-Nearest Neighbors model.
* Logistic_HeartAttack.ipynb: Implementation of the Logistic Regression model.
* Case_Study_Report.pdf: Detailed formal paper on the methodology and results.

## Dataset
The Heart Attack Dataset used in this study is sourced from Mendeley Data (T. A. Rashid and B. Hassan, 2022).
