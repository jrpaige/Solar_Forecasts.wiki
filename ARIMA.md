TIME SERIES MODEL

ARIMA	Term	Parameter	Notes	Plot Used
AR	AutoRegressive	[p]	Number of lags of Y to be used as predictors	[PACF]
Partial Autocorrelation
I	Integrated	[d]	Minimum number of differencing to make stationary number of lags	
MA	Moving Average	[q]	Order of the moving average term
number of lagged forecast errors	[ACF]
Autocorrelation



Plot		Math	Notes
PACF	Partial Autocorrelation	Image	- Know if that lag is needed in the AR term
- Partial autocorrelation of lag (k) of a series is the coefficient of that lag in the autoregression equation of Image.
- Image = current series
- Image = lag 1 of Image
- Partial AC of lag 3 Image = the coefficient Image of Image
ACF	Autocorrelation		- Conveys how many MA terms are required to remove any autocorrelation in the stationarized series.
AR
AR(1) = Y_t = a_1 Y_{t-1} + e_t

e = shock term = white noise
a1 is the AR coefficient at lag 1
linear regression dependent = yt independent = yt-1 coef a1 = slope of the line shocks are residuals to line

order of the model is the number of time lags used AR(2) = Y_t = a_1 Y_{t-1} + a_2 Y_{t-2} + e_t

model has 2 AR coefficients

MA
MA regress the values of the ts against the previous shock values of the same ts

MA(1) = Y_t = m_1 e_{t-1} + e_t = [value of the ts]x [ value of the shock at previous step] + [shock term for current time step]

MA(2) = Y_t = m_1 e_{t-1} + m_2 e_{t-2} + e_t

ARMA(1,1) = Y_t = a_1 Y_{t-1} + m_1 e_{t-1} + e_t