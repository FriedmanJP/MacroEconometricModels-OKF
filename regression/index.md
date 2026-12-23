# Regression Econometrics

## Linear, Regularized, and Equation-System Models

* [Linear Regression, Instrumental Variables, and Sample Selection](linear-iv.md) - Cross-sectional OLS, WLS, k-class 2SLS/LIML/Fuller instrumental variables, weak-IV Anderson-Rubin inference, wild cluster bootstrap, spatial Conley HAC covariance, and Heckman sample-selection estimators.
* [Quantile, Penalized, Robust Regression, and Variable Selection](quantile-penalized-robust.md) - Conditional quantile regression, elastic-net/LASSO/ridge coordinate-descent regularization, Huber/Tukey M- and MM-robust regression, and stepwise/GETS automated variable selection.
* [Seemingly Unrelated Regressions and Three-Stage Least Squares](systems.md) - Multi-equation Seemingly Unrelated Regressions (SUR) with optional Gaussian-MLE iteration and linear cross-equation restrictions, alongside Three-Stage Least Squares (3SLS) simultaneous-system estimation.

## Discrete Choice, Limited Dependent Variables, and Count Data

* [Binary, Ordered, Multinomial, and Rational-Inattention Discrete Choice](discrete-choice.md) - Binary logit and probit, cumulative-link ordered logit and probit with Brant parallel-regression tests, unordered multinomial logit with Hausman-McFadden IIA diagnostics, and Matejka-McKay rational-inattention discrete-choice solvers and MLE.
* [Censored, Truncated, and Count Data Regression](ldv-count.md) - Type-I censored Tobit and Hausman-Wise truncated-normal regression with McDonald-Moffitt marginal effects, alongside Poisson pseudo-MLE and Negative Binomial 2 count models with overdispersion tests and incidence rate ratios.

## Panel, Causal, Moment, and Nonparametric Estimation

* [Static, Dynamic, IV, Nonlinear, and Heterogeneous Panel Estimators](panel.md) - Fixed-effects, random-effects, first-difference, Mundlak CRE, high-dimensional FE absorption, Arellano-Bond and Blundell-Bond dynamic GMM, panel IV/Hausman-Taylor, panel logit/probit, Pooled Mean Group ARDL, and panel cointegrating regression.
* [Difference-in-Differences, Event-Study LP, and Regression Discontinuity](causal.md) - Staggered Difference-in-Differences (TWFE, Callaway-Sant'Anna, Sun-Abraham, Borusyak-Jaravel-Spiess, de Chaisemartin-D'Haultfoeuille), event-study local projections, LP-DiD, Goodman-Bacon and HonestDiD diagnostics, and sharp/fuzzy local-polynomial RDD.
* [Generalized and Simulated Method of Moments](gmm-smm.md) - One-step, two-step, iterated, and continuously updated GMM, simulation-based SMM with autocovariance moment kernels, Bartlett-HAC optimal weighting, Hansen J and Andrews-Lu MMSC diagnostics, and bijective box-constraint parameter transforms.
* [Kernel Density, Local Polynomial, LOWESS, Binscatter, and Spline Nonparametrics](nonparametric.md) - Univariate kernel density estimation with Silverman and Sheather-Jones bandwidths, Nadaraya-Watson and local-polynomial kernel regression, Cleveland robust LOWESS smoothing, and compositions with covariate-adjusted binscatter and B-spline series regression.
