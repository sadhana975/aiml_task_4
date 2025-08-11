# Logistic Regression - Breast Cancer Classification

##  Project Overview
This project builds a binary classifier using *Logistic Regression* on the *Breast Cancer Wisconsin Dataset* to predict whether a tumor is malignant or benign.

##  Steps:
1. Load dataset from sklearn.datasets.
2. Preprocess data (scaling, train-test split).
3. Check assumptions:
   - No perfect multicollinearity.
   - Linearity between logit and features.
   - No extreme outliers.
   - Large enough sample size.
4. Train logistic regression model.
5. Evaluate using:
   - Confusion Matrix
   - Precision, Recall, F1-score
   - ROC-AUC score & curve

##  Results
- *ROC-AUC Score*: ~0.99
- High precision and recall on both classes.

##  Libraries Used
- pandas, numpy, matplotlib, seaborn
- scikit-learn

##  Learning Outcomes
- Understanding Logistic Regression.
- Evaluating binary classifiers.
- Checking model assumptions.
