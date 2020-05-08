Ensuring a series is stationary makes the forecasts more reliable.
1. has zero trend
2. variance is constant 
3. autocorrelation is constant

Tests for stationarity: Adf, KPSS, PP

Results of Dickey-Fuller Test [ADF]:
Test Statistic          
- more negative means more likely to be stationary 
p-value         
- if p-value is smaller than 0.05, reject H0. Reject non-stationarity
#Lags Used
Critical Values
- if you want p value of 5%, p value needs to be below the critical value shown 

adf only tests for trend stationarity

Other transformations used for achieving stationarity:
- log 
- square root
- proportional change
-- (df.shift(1)/df)
