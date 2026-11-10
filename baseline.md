# Comparing Gradient Boosting and Regularized Linear Models for Hourly Load Forecasting

## Group
Group Crystal: Crystal, Frank, Nii

## Changes since the proposal
Replaced t-1 and t-2 lagged features with t-25 and t-48 alongside t-24 and t-168 to get day-ahead forecasts and make persistence easier to beat. Added cyclical temporal indicators for the month to capture annual seasonal load variations alongside the daily and weekly patterns.

## Data
Dataset: PJM Hourly Energy Consumption
Number of samples (N): 32728 loaded for target region (PJM Load)
Number of inputs (11): Lagged features (t-24, t-25, t-48 and t-168), cyclic temporal indicators (sine and cosine for hour, day of week and month) and binary is it holiday
The output: PJM_Load (Hourly regional electricity consumption in MW)
Dropped rows: Dropped 168 rows to remove any rows that created NaN values from t-168 lagged data. We did not want NaN values to affect the model

## Split
The split strategy was a Chronological time series split without shuffling. For the train/test split, used an 80/20 split with Training set size= 26182 and Test set size= 6546. No seed has been set yet since this is deterministic and time-ordered.

## Baseline
Ridge Regression using `sklearn.linear_model.Ridge` with StandardScaler feature normalization. Grid tuned over 100 logarithmically spaced regularization parameters across α in [10^(-3), 10^3]. 5-fold cross validation on the training set. Chosen α=1.51991.

## Result
Overall Test Score: Test RMSE: 2,343.83 MW; Test MAE: 1,714.40 MW; Test R^2: 0.8529
Seasonal Error Breakdown (RMSE): Winter: 1,807.02 MW; Spring: 1,950.74 MW; Fall: 2,150.08 MW; Summer: 3,138.58 MW
The errors were evaluated directly on the held-out 20% chronological test set. The seasonal standard error breakdown highlights a severe increase in variance and error magnitude during summer peak demand.

## Issues found
Seasonal Non-Linearity: Ridge Regression performs significantly worse during the Summer season (RMSE of 3,138.58 MW vs 1,807.02 MW in Winter). Linear models struggle with non-linear temperature/air-conditioning demand spikes that are not explicitly captured by linear lag features or month sine/cosine cycles. We are considering how to address this in our next steps.

## Next steps
XGBoost & MLP Implementation: Train and tune the non-linear comparative models (XGBoost and MLP) on the identical 80/20 train/test split to evaluate performance against the Ridge baseline.
Feature Engineering Updates: Construct rolling window aggregations (roll_mean_24, roll_std_24, roll_max_168) to capture short-term demand trends and volatility. This is a consideration and we don’t know if it’ll add any improvements
Evaluation & Visualizations: Compute MAPE and block-bootstrapped error confidence intervals on test residuals, and plot the two-week actual vs. predicted MW load curve.

## Code
[GroupCrystal project](https://github.com/Frank-Xiao2002/GroupCrystalProject) 
