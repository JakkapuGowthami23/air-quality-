# Machine Learning-Based Air Quality Prediction and Analysis

Next-hour Carbon Monoxide (CO) forecasting using the UCI Air Quality dataset.
Course project for Advanced Python Programming (DSC 502), SRM University–AP.

## Overview
This project predicts the CO concentration one hour ahead from historical
hourly air quality measurements. It compares a Linear Regression baseline with
a Random Forest Regressor and uses feature importance to show which inputs
drive the predictions.

## Dataset
- Source: [UCI Air Quality dataset](https://archive.ics.uci.edu/dataset/360/air+quality)
- Hourly gas-sensor, pollutant and weather readings from an Italian city,
  10 Mar 2004 – 4 Apr 2005 (9,357 rows after processing)

## Method
1. Replace the `-200` missing-value flag with `NaN`; drop `NMHC(GT)`
2. Extract Hour, Day, Month and Weekday from the timestamp
3. Build the target `CO(GT)` at t+1, keeping only consecutive hourly rows
4. Chronological 80/20 train–test split (no shuffling), with median imputation
   fitted on the training set only
5. Train Linear Regression and Random Forest (200 trees, max depth 15)
6. Evaluate with MAE, MSE, RMSE and R²; compute feature importances

## Results
| Metric | Linear Regression | Random Forest |
|--------|-------------------|---------------|
| MAE    | 0.4907            | **0.4251**    |
| MSE    | 0.5454            | **0.3716**    |
| RMSE   | 0.7385            | **0.6096**    |
| R²     | 0.6983            | **0.7944**    |

Top features: `CO(GT)` (0.628), Hour (0.087), `PT08.S2(NMHC)` (0.068),
`C6H6(GT)` (0.053).

## Tech stack
Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, Google Colab

## Repository contents
- `notebook.ipynb` – full code (data loading to evaluation)
- `paper/` – research paper (LaTeX source and PDF)
- `results/` – prediction and metric CSVs

## Run it
Open the notebook in Google Colab, upload the dataset ZIP when prompted,
and run all cells.

## Limitations
Single-station, offline dataset; next-hour CO only; no real-time data.

## Author
J. Gowthami (AP26122060026), guided by Dr. Soma Chatterjee
