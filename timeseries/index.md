# Filtering, seasonal adjustment, and spectral analysis

* [Trend-Cycle Filters](filters.md) - Decompose univariate macroeconomic time series into trend and cyclical components via Hodrick-Prescott, Phillips-Shi boosted HP, Hamilton regression, Baxter-King band-pass, and Beveridge-Nelson filters.
* [X-13ARIMA-SEATS Seasonal Adjustment](x13.md) - Remove calendar effects, outliers, and seasonal fluctuations from monthly and quarterly series using a pure-Julia X-13ARIMA-SEATS regARIMA, SEATS, and X-11 decomposition engine.
* [Autocorrelation and Spectral Analysis](spectral.md) - Estimate sample autocorrelations, cross-correlations, nonparametric and parametric spectral densities, cross-spectra, filter transfer functions, ideal band-pass decompositions, and frequency-domain white-noise tests.

# Linear and state-space dynamics

* [ARIMA, SARIMA, and ARFIMA Models](arima.md) - Estimate, select, diagnose, and forecast autoregressive, moving-average, integrated ARIMA, multiplicative seasonal SARIMA, and long-memory fractionally integrated ARFIMA models.
* [Linear-Gaussian State-Space and Unobserved Components Models](statespace.md) - Specify, estimate by prediction-error maximum likelihood, filter, smooth, simulation-smooth, and forecast custom linear-Gaussian state-space systems, unobserved-components models, and time-varying-parameter regressions.

# Conditional and stochastic volatility

* [ARCH, GARCH, Long-Memory, and GARCH-MIDAS Volatility Models](garch.md) - Model symmetric, asymmetric, integrated, component, power, fractionally integrated, and mixed-frequency conditional return volatility with QML sandwich inference, stability diagnostics, and variance forecasting.
* [Bayesian Stochastic Volatility Models](sv.md) - Estimate latent autoregressive log-volatility models with Gaussian or Student-t innovations and return-volatility leverage via Kim-Shephard-Chib and Omori mixture Gibbs sampling.

# Nonlinear regimes, dynamic regressions, and forecast evaluation

* [Markov-Switching, Threshold, and Smooth-Transition Models](regime-switching.md) - Estimate discrete Markov-switching regressions and Hamilton MS-AR models, two-regime threshold and SETAR regressions, and logistic or exponential STAR models with linearity tests and simulation forecasting.
* [ARDL and Nonlinear ARDL Models](ardl.md) - Estimate autoregressive distributed lag and partial-sum nonlinear ARDL regressions with common-sample lag selection, delta-method long-run multipliers, Pesaran-Shin-Smith and Narayan bounds tests, symmetry Wald tests, and dynamic multipliers.
* [MIDAS and Single-Equation Cointegrating Regressions](midas-cointreg.md) - Estimate mixed-data sampling regressions linking low-frequency targets to high-frequency indicators alongside single-equation FMOLS, CCR, and DOLS cointegrating regressions.
* [Forecast Accuracy, Predictive Ability Tests, and Combination](forecast-evaluation.md) - Evaluate point-forecast errors and Theil MSE decompositions, test equal predictive ability, nested MSPE improvement, unbiasedness, and encompassing, and combine competing forecasts.
