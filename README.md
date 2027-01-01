# Project 1: House Price Prediction with Linear Regression

**Dataset:** King County (Seattle) house sales, 21,613 houses, 21 columns (Kaggle)
**Goal:** Predict sale price using Linear Regression only

## Steps
1. EDA: price is right-skewed; sqft_living, grade, sqft_above most correlated
2. Preprocessing: dropped id, extracted sale_year from date, one-hot encoded zipcode
3. Baseline Linear Regression, then log-transformed target version

## Results (test set, 20% split)
| Model | MAE | RMSE | R² | Median error | MAPE |
|---|---|---|---|---|---|
| Baseline | $98k | $170k | 0.81 | $64.6k | 19.5% |
| Log target | $81k | $222k | 0.67 | $44.6k | 13.9% |

## Key findings
- Residual plot of the baseline fanned out (bigger errors on expensive houses); the log transform fixed this
- Baseline made 13 negative price predictions; log model made 0
- One 13,540 sqft house caused 53% of the log model's squared error
  (R² without it: 0.85, shown only as a diagnostic)
- Weights: waterfront (+59%), grade (+10% per level), view and condition (~+6%)
- sqft_living = sqft_above + sqft_basement, so those weights are unreliable (multicollinearity)

## Limitations
- Linear model cannot capture non-linear effects
- Data covers only 2014-2015
- Extreme houses are predicted poorly

## What I learned
encoding categories, log transforms, reading residual plots, why one metric isn't enough.
