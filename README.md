# Breast Cancer Disease Prediction using Logistic Regression from Scratch

## Overview

This project implements Logistic Regression from scratch using NumPy without using scikit-learn's LogisticRegression class.

The model is trained to predict breast cancer disease based on patient health indicators.

## Features

- Logistic Regression implemented from scratch
- Sigmoid activation
- Binary Cross Entropy Loss
- Gradient Descent Optimization
- Min-Max Normalization
- Train/Test Split

## Dataset

Breast Cancer Wisconsin Dataset

## Results

Accuracy achieved: 93%

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn (only for train-test split and dataset utilities)

## Example

```python
model = LogisticRegression(
    learning_rate=0.01,
    iters=1000
)

model.fit(X_train, y_train)

predictions = model.predict(X_test)