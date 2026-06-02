# Logistic Regression — Bank Customer Churn

Predicts whether a bank customer will churn using logistic regression on a dataset of 10,000 customer records.

## Why It's a Regression Model

Despite producing a classification output, logistic regression is a linear model. It computes a weighted sum of features — exactly like linear regression — and passes that through a sigmoid function to produce a probability between 0 and 1. The coefficients are directly interpretable: a larger positive coefficient means that feature pushes toward churn, a larger negative one means the opposite. This interpretability is one of the main reasons to use it over a black-box classifier when the goal is understanding the drivers of churn, not just predicting it.

## Setup

Features include credit score, country, age, tenure, balance, number of products, and activity status. Categorical features are one-hot encoded, numerics are scaled, and the dataset is split 80/20.

## Results

| Metric | Value |
|--------|-------|
| Accuracy | 81.60% |
| AUC | 0.744 |

![Confusion matrix](output/logreg_churn_confmat.png)

![ROC curve](output/logreg_churn_roc.png)

An AUC of 0.744 means the model ranks a random churner above a random non-churner about 74% of the time — reasonable but not strong. The confusion matrix shows more false negatives than false positives, which is the typical failure mode when the churned class is a minority: the model defaults toward predicting "no churn" because it's right more often that way.

![Feature importance](output/logreg_churn_importance.png)

The strongest positive coefficient is country and the strongest negative is active_member status. The latter makes intuitive sense — customers who actively use the bank are much less likely to leave.
