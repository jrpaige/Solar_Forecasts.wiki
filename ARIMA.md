[Mathmatical Structure of ARIMA](http://people.duke.edu/~rnau/Mathematical_structure_of_ARIMA_models--Robert_Nau.pdf)


TIME SERIES MODEL
Y_t = \mu + Y_{t-1} 
+ \phi (Y_{t-1} - Y_{t-2}) 
-  \theta  \times  \epsilon_{t-1}

| ARIMA | Term |Order Parameter|Notes |Equation| Plot Used|
|:------:|:------:|:------:|:------|:------|:------:|
|AR|AutoRegressive|[p]| Number of lags of Y to be used as predictors<br> &nbsp; <img src="https://latex.codecogs.com/gif.latex?\epsilon" /> = shock term <br> &nbsp; <img src="https://latex.codecogs.com/gif.latex?\alpha_1"  /> AR coef at lag 1        |  |[PACF] <br>Partial Autocorrelation |
||||
|I|Integrated|[d]| Minimum number of differencing to make stationary number of lags| | |
||||
|MA|Moving Average|[q] | Order of the moving average term <br> number of lagged forecast errors. <br> &nbsp; &nbsp; [value of the t's] <br>x &nbsp;[value of the shock at previous step] <br>+ &nbsp;[shock term for current time step]| <img src="https://latex.codecogs.com/gif.latex?Y_t&space;=&space;m_1&space;\epsilon_{t-1}&space;&plus;&space;\epsilon_t" />     |[ACF] <br>Autocorrelation |
|ARMA|AutoRegressive Moving Average|[p,q]||<img src="https://latex.codecogs.com/gif.latex?Y_t&space;=&space;\alpha_1&space;Y_{t-1}&space;&plus;&space;m_1&space;\epsilon_{t-1}&space;&plus;&space;\epsilon&space;_t"/>|||

<br>
<br>
<br>

|Plot ||Math |Notes|
|:----------:|:-------------|:--------|:------|
|**PACF**| Partial Autocorrelation |<img src="https://latex.codecogs.com/gif.latex?Y_t&space;=&space;\alpha_0&space;&plus;&space;\alpha_1&space;Y_{t-1}&space;&plus;&space;\alpha_2&space;Y_{t-2}&space;&plus;&space;\alpha_3&space;Y_{t-3}"/>|- Know if that lag is needed in the AR term <br> - Partial autocorrelation of lag (k) of a series is the coefficient of that lag in the autoregression equation of <img src="https://latex.codecogs.com/gif.latex?\inline&space;\dpi{100}&space;Y"/>.<br> - <img src="https://latex.codecogs.com/gif.latex?\inline&space;\dpi{100}&space;\small&space;Y_t"/>  = current series <br> - <img src="https://latex.codecogs.com/gif.latex?\inline&space;\dpi{100}&space;Y_{t-1}"/>  = lag 1 of <img src="https://latex.codecogs.com/gif.latex?\inline&space;\dpi{100}&space;Y"/>  <br>- Partial AC of lag 3  <img src="https://latex.codecogs.com/gif.latex?\inline&space;\dpi{100}&space;\small&space;\left&space;[Y_{t-3}&space;\right&space;]"/>  = the coefficient  <img src="https://latex.codecogs.com/gif.latex?\inline&space;\dpi{100}&space;\alpha_3"/> of <img src="https://latex.codecogs.com/gif.latex?\inline&space;\dpi{100}&space;Y_{t-3}"/>|
|**ACF**| Autocorrelation||- Conveys how many MA terms are required to remove any autocorrelation in the stationarized series.


<br>
<br>
<be>
	

### AR
AR(1) = <img src="https://latex.codecogs.com/gif.latex?Y_t&space;=&space;\alpha_1&space;Y_{t-1}&space;&plus;&space;\epsilon_t" />
- <img src="https://latex.codecogs.com/gif.latex?\epsilon"  /> = shock term = white noise 
- <img src="https://latex.codecogs.com/gif.latex?\alpha_1"  /> is the AR coefficient at lag 1

linear regression
dependent = <img src="https://latex.codecogs.com/gif.latex?Y_t" /> 
independent = <img src="https://latex.codecogs.com/gif.latex?Y_{t-1}" />
coef a1 = slope of the line
shocks are residuals to line

order of the model is the number of time lags used
AR(2) = <img src="https://latex.codecogs.com/gif.latex?Y_t&space;=&space;\alpha_1&space;Y_{t-1}&space;&plus;&space;\alpha_2&space;Y_{t-2}&space;&plus;&space;\epsilon_t"  />

model has 2 AR coefficients

### MA
MA 
regress the values of the ts against the previous shock values of the same ts 

MA(1) = <img src="https://latex.codecogs.com/gif.latex?Y_t&space;=&space;m_1&space;\epsilon_{t-1}&space;&plus;&space;\epsilon_t"  />
 = [value of the ts] x [ value of the shock at previous step] + [shock term for current time step]
 
MA(2) = <img src="https://latex.codecogs.com/gif.latex?Y_t&space;=&space;m_1&space;\epsilon_{t-1}&space;&plus;&space;m_2&space;\epsilon_{t-2}&space;&plus;&space;\epsilon_t"  />

ARMA(1,1) = <img src="https://latex.codecogs.com/gif.latex?Y_t&space;=&space;\alpha_1&space;Y_{t-1}&space;&plus;&space;m_1&space;\epsilon_{t-1}&space;&plus;&space;\epsilon&space;_t" />




ARIMA (0,0,1) random walk <br>
Y_t = \mu + Y_{t-1}<br>
<img src="https://latex.codecogs.com/gif.latex?Y_t&space;=&space;\mu&space;&plus;&space;Y_{t-1}" />


ARIMA (1,1,0) differenced first-order autoregressive model<br>
Y_t = \mu + Y_{t-1} + \phi(Y_{t-1} - Y_{t-2})<br>
<img src="https://latex.codecogs.com/gif.latex?Y_t&space;=&space;\mu&space;&plus;&space;Y_{t-1}&space;&plus;&space;\phi(Y_{t-1}&space;-&space;Y_{t-2})"  />

ARIMA(0,1,1) with constant <br>
= simple exponential smoothing with growth <br>
Y_t = \mu + Y_{t-1} - \theta  \times  \epsilon_{t-1}<br>
<img src="https://latex.codecogs.com/gif.latex?Y_t&space;=&space;\mu&space;&plus;&space;Y_{t-1}&space;-&space;\theta&space;\times&space;\epsilon_{t-1}"  />

ARIMA(1,1,1) <br>
Y_t = \mu + Y_{t-1}  <br> 
&nbsp; &nbsp; &nbsp;&nbsp;+ \phi (Y_{t-1} - Y_{t-2}) <br> &nbsp;&nbsp;&nbsp;&nbsp; -  \theta  \times  \epsilon_{t-1} <br>
<img src="https://latex.codecogs.com/gif.latex?Y_t&space;=&space;\mu&space;&plus;&space;Y_{t-1}&space;&plus;&space;\phi&space;(Y_{t-1}&space;-&space;Y_{t-2})&space;-&space;\theta&space;\times&space;\epsilon_{t-1}" />

X_t = (1+ \beta_1)X_{t-1} - \beta_1 X_{t-2} + \delta + u_t +  \alpha_1 u_{t-1} <br>
<img src="https://latex.codecogs.com/gif.latex?X_t&space;=&space;(1&plus;&space;\beta_1)X_{t-1}&space;-&space;\beta_1&space;X_{t-2}&space;&plus;&space;\delta&space;&plus;&space;u_t&space;&plus;&space;\alpha_1&space;u_{t-1}"  />



AR = <br>
X_t = \sum_{j=1}^{p} \phi _j X_{t-j} + \omega _t <br>
<img src="https://latex.codecogs.com/gif.latex?X_t&space;=&space;\sum_{j=1}^{p}&space;\phi&space;_j&space;X_{t-j}&space;&plus;&space;\omega&space;_t" />

MA<br>
X_t = \omega _t +    \sum_{j=1}^q \theta_j\omega_{t-j} <br>
<img src="https://latex.codecogs.com/gif.latex?X_t&space;=&space;\omega&space;_t&space;&plus;&space;\sum_{j=1}^q&space;\theta_j\omega_{t-j}" />

ARMA = 
X_t = \sum_{j=1}^{p} \phi _j X_{t-j} +    \sum_{j=1}^q \theta_j\omega_{t-j} +  \omega _t
<img src="https://latex.codecogs.com/gif.latex?X_t&space;=&space;\sum_{j=1}^{p}&space;\phi&space;_j&space;X_{t-j}&space;&plus;&space;\sum_{j=1}^q&space;\theta_j\omega_{t-j}&space;&plus;&space;\omega&space;_t" />


If p=0, X_t = /omega_t, no autoregressive term

white noise model = ARIMA(0,0,0)


ARIMA = C + \phi_1 Y_{t-1} + \phi_1 Y_{t-2} + \epsilon_t - \theta_1 \times \epsilon_{t-1} 

-----AR(1) = C + \phi_1 Y_{t-1} + \epsilon_t
-----MA(1)= C + \epsilon_t - \theta_1 \epsilon_{t-1}
-----I(1) = \phi_1 Y_{t-2}
-----ARMA = C + \phi_1 Y_{t-1} + \epsilon_t - \theta_1 \epsilon_{t-1}

<img src="https://latex.codecogs.com/gif.latex?ARIMA&space;=&space;C&space;&plus;&space;\phi_1&space;Y_{t-1}&space;&plus;&space;\phi_1&space;Y_{t-2}&space;&plus;&space;\epsilon_t&space;-&space;\theta_1&space;\times&space;\epsilon_{t-1}&space;----- <br> AR(1)&space;=&space;C&space;&plus;&space;\phi_1&space;Y_{t-1}&space;&plus;&space;\epsilon_t&space;-----MA(1)=&space;C&space;&plus;&space;\epsilon_t&space;-&space;\theta_1&space;\epsilon_{t-1}&space;-----I(1)&space;=&space;\phi_1&space;Y_{t-2}&space;-----ARMA&space;=&space;C&space;&plus;&space;\phi_1&space;Y_{t-1}&space;&plus;&space;\epsilon_t&space;-&space;\theta_1&space;\epsilon_{t-1}"  />