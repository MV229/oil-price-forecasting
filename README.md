# Brent Crude Oil Price Forecasting

Time series forecasting of Brent crude oil prices using Facebook Prophet.
Relevant to the energy sector in Stavanger, Norway.

## Dataset
- Source: Kaggle — Brent Oil Prices
- 9,011 daily price records from 1987 to present

## Methods
- Exploratory Data Analysis (EDA)
- Feature Engineering (rolling averages, lag features)
- Time Series Forecasting using Facebook Prophet
- Model Evaluation

## Results
- Forecasted 365 days of future Brent crude prices
- MAE: $6.86 — model predictions off by $6.86 on average
- RMSE: $10.99
- Identified clear yearly seasonality patterns in oil price trends

## Charts
![Price History](oil_price_history.png)
![Forecast](oil_price_forecast.png)

## Tools Used
Python, Pandas, Prophet, Matplotlib, Scikit-learn, Google Colab

## Author
Vishakha Ratolikar
MSc Data Science — University of Stavanger
