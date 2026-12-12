# House Price Prediction (Machine Learning)

**Day 2** of my December Data Science Challenge: building and comparing regression models (**Linear Regression** vs. **Random Forest Regressor**) to predict median house prices using Python and `scikit-learn`.

## Dataset
- **Source:** California Housing Dataset (built into `scikit-learn` via `fetch_california_housing`)
- **Size:** 20,640 rows, 8 numeric features (`MedInc`, `HouseAge`, `AveRooms`, `Latitude`, `Longitude`, etc.)

## What This Notebook Covers
1. **Exploratory Data Analysis:** Missing-value check, correlation heatmap, and target price distribution.
2. **Baseline vs. Tree Model:** Trained both **Linear Regression** and **Random Forest Regressor** on an 80/20 train-test split.
3. **Evaluation & Insights:** Evaluated models using **RMSE** and **R² Score**, plotted Actual vs. Predicted values, and extracted the top features driving house prices.

## How to Run
1. Open `house_price_prediction.ipynb` in **Google Colab** or **Jupyter Notebook**.
2. Click **Runtime → Run all** (no external CSV download needed!).
