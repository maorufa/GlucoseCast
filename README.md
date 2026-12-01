# GlucoseCast

### Short-Term Blood Glucose Forecasting Using Linear Regression from Scratch

## Overview

GlucoseCast is a machine learning project focused on short-term blood glucose forecasting using Continuous Glucose Monitoring (CGM) data.

The primary objective is to understand and implement Linear Regression from scratch using Python and NumPy, without using Scikit-learn to train the model.

## Objectives

- Understand the mathematical foundations of Linear Regression.
- Implement Multiple Linear Regression using NumPy.
- Implement Mean Squared Error (MSE) and Gradient Descent.
- Forecast glucose levels 15 minutes ahead using historical CGM readings.
- Evaluate predictions using MAE, RMSE and R².
- Compare the model against a persistence baseline.

## Dataset

**Name:** The Open D1NAMO Dataset

**Authors:** Fabien Dubosson, Jean-Eudes Ranvier, Stefano Bromuri, Jean-Paul Calbimonte, Juan Ruiz, and Michael Schumacher.

**Year:** 2018

**Source:** [Zenodo — D1NAMO Dataset](https://doi.org/10.5281/zenodo.5651217)

The project uses glucose measurements from the D1NAMO dataset. The original dataset is not included in this repository.

## Methodology

### Input features

- Glucose at t − 10 minutes
- Glucose at t − 5 minutes
- Glucose at time t

### Prediction target

Glucose at t + 15 minutes.

### Algorithm

Multiple Linear Regression implemented from scratch using NumPy.

### Optimization

Gradient Descent using Mean Squared Error.

### Evaluation metrics

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Coefficient of Determination (R²)

### Baseline

Persistence forecasting, using the current glucose measurement as the future prediction.

## Repository Structure

```text
GlucoseCast/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
├── notebooks/
├── src/
└── results/
```

## Current Experimental Results

The following are the initial reported results. They will be finalized after verifying the forecasting horizon and evaluation procedure.

| Metric | Linear Regression | Persistence Baseline |
|---|---:|---:|
| MAE | 0.3017 | 0.1998 |
| RMSE | 0.4520 | 0.3062 |
| R² | 0.9903 | 0.9956 |

The persistence baseline currently performs better than Linear Regression. This highlights the importance of comparing machine learning models against simple forecasting approaches.

## Implementation

The complete experiment is documented in the Jupyter Notebook:

`notebooks/01_linear_regression_from_scratch.ipynb`

## Reference

Dubosson, F., Ranvier, J.-E., Bromuri, S., Calbimonte, J.-P., Ruiz, J., & Schumacher, M. (2018). *The open D1NAMO dataset: A multi-modal dataset for research on non-invasive type 1 diabetes management* (Version 1.2.0) [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.5651217
