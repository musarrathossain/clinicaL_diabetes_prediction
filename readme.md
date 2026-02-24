Predictive Analysis of Diabetes Risk via Clinical Metrics

Project Overview
This repository contains a machine learning pipeline designed to predict the onset of diabetes based on diagnostic measurements. By utilizing a **Random Forest Classifier**, this project demonstrates how ensemble learning can be applied to clinical tabular data to assist in early-stage medical decision-making.

Scientific Objectives
Classification: Perform binary classification to distinguish between diabetic and non-diabetic patients.
Interpretability: Utilize feature importance ranking to identify the most significant physiological indicators of diabetes.
Reproducibility: Provide a structured environment and documented code for secondary research verification.

Dataset Description
The model is trained on the **Pima Indians Diabetes Dataset**. The features include:
Glucose: Plasma glucose concentration.
BMI: Body mass index (weight in kg/(height in m)^2).
Age: Years.
Insulin: 2-Hour serum insulin (mu U/ml).
Diabetes Pedigree Function: A function that scores the likelihood of diabetes based on family history.

Methodology & Implementation
1. Exploratory Data Analysis (EDA):Correlation heatmaps were used to examine the relationship between clinical variables.
2. Preprocessing:Data was partitioned into an **80/20 train-test split** to ensure unbiased evaluation.
3. Model Selection: A Random Forest Classifier with 100 estimators was implemented for its robustness against overfitting.
4. Evaluation: The model was assessed using Precision, Recall, and the F1-Score to account for clinical sensitivity.

Key Results
Dominant Predictors:The analysis identified **Glucose levels** and **BMI** as the highest weighted features in predicting diabetes.
Performance: 72% Accuracy on the test cohort.

Setup and Installation
To replicate this study, ensure you have Python installed, then:

1. Clone this repository:
   git clone [https://github.com/YOUR_USERNAME/clinical-diabetes-prediction.git](https://github.com/YOUR_USERNAME/clinical-diabetes-prediction.git)
2. Install dependencies:
   pip install -r requirements.txt
3. Run the Jupyter notebook:
   jupyter notebook Diabetes_Prediction_Pipeline.ipynb
4. 