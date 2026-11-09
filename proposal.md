# Comparing Gradient Boosting and Regularized Linear Models for Hourly Load Forecasting

## Group
1030865 Group Crystal

## Topic
own

## Question
Can gradient boosting models significantly outperform lagged linear models in forecasting regional hourly electricity consumption across seasonal shifts?

## Why it matters
Grid operators need accurate short-term load forecasts to optimize generator dispatch and allocate renewable resources effectively. Improved hourly precision helps prevent regional blackouts and lowers operational costs.

## Data
https://www.kaggle.com/datasets/robikscube/hourly-energy-consumption
The Kaggle dataset pjm_hourly_est.csv has 178,262 rows of data  where each row represents an hourly timestamp across 12 sub-regions/grids. We will feature engineer historical lagged features for t-1, t-2, t-24, t-168 and cyclic temporal indicators for the day of week and hour of the day. We will also use pandas' built-in USFederalHolidayCalendar to map datetime to a variable ‘Is holiday’ feature..

## Baseline
Ridge regression trained on historical lagged demand features (t-1, t-2, t-24, t-168) and cyclic temporal indicators, tuned via inner cross-validation over the regularization parameter alpha.

## Comparison
Gradient Boosting Regressor (XGBoost) and a Multi-Layer Perceptron (MLP), trained on the same temporal lag features to capture nonlinear peak load behaviors.

## Evaluation
Root Mean Squared Error (RMSE) and Mean Absolute Percentage Error (MAPE) evaluated on a chronological 80/20 train/test split using rolling-origin time-series validation without shuffling. Error bars are estimated via block bootstrapping on test residuals.

## Key figure
A multi-line plot displaying true vs. predicted hourly energy load (in MW) over a two-week test window, comparing Ridge, XGBoost, and MLP performance against actual grid demand curves.

## Risks and fallback
High noise from extreme weather events could make complex models overfit without clear gains; as a fallback, we will simplify the target to predicting daily peak load hours using Ridge regression alone.

## Who does what
* Crystal: Data cleaning, temporal feature engineering, and baseline Ridge model implementation.
* Frank: XGBoost and MLP implementation, hyperparameter tuning, and time-series evaluation.
* Nii: MLP setup and model optimization, metric evaluation and visualization of key results and figures

## AI plan
Gemini / ChatGPT / Claude for code debugging and text polish; GitHub Copilot for boilerplate Pandas data handling and plotting scripts.

