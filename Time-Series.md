ARIMA 

SEASONALITY & TREND
Data did not show any signs of seasonality or trends.
cyclicality white noise However, data was not initially stationary.

STATIONARITY
Ensuring a series is stationary makes the forecasts more reliable.

has zero trend
variance is constant
autocorrelation is constant
Tests for stationarity: Adf, KPSS, PP

Results of Dickey-Fuller Test [ADF]: Test Statistic

more negative means more likely to be stationary p-value
if p-value is smaller than 0.05, reject H0. Reject non-stationarity #Lags Used Critical Values
if you want p value of 5%, p value needs to be below the critical value shown
df only tests for trend stationarity

Within this data, stationarity had to be achieved by taking the change in cost_per_watt from one week to the next, aka differencing the data. Differencing can help stabilize the mean of a time series by removing changes in the level of a time series, and therefore eliminating (or reducing) any trend and seasonality.

Other transformations used for achieving stationarity:

log
square root
proportional change
(df.shift(1)/df)