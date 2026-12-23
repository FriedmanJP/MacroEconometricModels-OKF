---
okf_version: "0.3"
title: MacroEconometricModels.jl
description: Feature, estimator, solver, and API knowledge bundle for MacroEconometricModels.jl v2.2.0 in Julia; use it to discover and apply empirical and structural macroeconometric methods.
license: Apache-2.0
---

# Package overview

* [MacroEconometricModels.jl](overview.md) - Pure-Julia package for empirical and structural macroeconometrics spanning time-series, multivariate, regression, panel, hypothesis-testing, input-output, and dynamic general-equilibrium analysis.

# Domains

* [Data Architecture](data/index.md) - Typed time-series, panel, and cross-section containers, reversible transformation pipelines, preprocessing, outlier and missing-data imputation, benchmark datasets, and synthetic DGP simulators.
* [Univariate Time Series](timeseries/index.md) - Trend-cycle filters, X-13ARIMA-SEATS seasonal adjustment, spectral analysis, ARIMA/SARIMA/ARFIMA, state-space models, ARCH/GARCH/SV volatility, regime switching, ARDL/NARDL, MIDAS, cointegrating regression, and forecast evaluation.
* [Multivariate Time Series](multivariate/index.md) - VAR/QVAR, BVAR/TVP-VAR/MF-VAR, VECM/SVEC, Panel VAR, economic and statistical SVAR identification, non-fundamental SVARMA, innovation accounting, Local Projections, factor models, FAVAR, nowcasting, and MGARCH.
* [Regression Econometrics](regression/index.md) - OLS/WLS/IV, quantile/penalized/robust regression, SUR/3SLS systems, discrete choice and RI logit, censored/truncated/selection/count models, panel estimators, DiD/RDD causal inference, GMM/SMM, and nonparametrics.
* [Hypothesis Testing](teststat/index.md) - Classical and break-robust unit-root and bubble tests, system and residual cointegration tests, structural-break dating, first- and second-generation panel tests, and specification diagnostics.
* [Structural Macroeconomics](structural/index.md) - Equilibrium `@block`/`@model`/`@agent` DSL and `Presets`, perturbation, Epstein-Zin, ABCD invertibility, global and OccBin solvers, HANK/SAM/sovereign default, continuous-time HJB-KFE, OLG, rational inattention, structural estimation, and policy counterfactuals.
* [Input-Output Economics](io/index.md) - Classical Leontief and Ghosh models, multipliers, linkages, SDA, RAS/GRAS balancing, environmental footprints, multi-regional GVC trade accounting, official MRIO downloaders, and Baqaee-Farhi nonlinear production networks.
* [Runtime Infrastructure](infrastructure/index.md) - Core abstract hierarchy, `StatsAPI` conformance, JLD2 v2 serialization, reproducibility manifests, Kalman and HAC numerical kernels, multi-backend `report` and `refs`, and `plot_result` static/interactive graphics.
