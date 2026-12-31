---
type: Package
title: MacroEconometricModels.jl
description: Pure-Julia package for empirical and structural macroeconometrics spanning time-series, multivariate, regression, panel, hypothesis-testing, input-output, and dynamic general-equilibrium analysis.
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e
tags: [macroeconometrics, julia, time-series, svar, local-projections, dsge, hank, panel, input-output]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:00:36Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-26T13:59:17Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:21:58Z" }
sources:
  - id: upstream-repo
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e
    title: MacroEconometricModels.jl v2.2.2 repository
  - id: upstream-readme
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/README.md
    title: MacroEconometricModels.jl v2.2.2 README
  - id: upstream-project
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/Project.toml
    title: MacroEconometricModels.jl v2.2.2 Project.toml
  - id: upstream-api
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api.md
    title: MacroEconometricModels.jl v2.2.2 Eleven-Pillar API Reference
---

`MacroEconometricModels.jl` (version `2.2.2`, commit `5581f91e`, Zenodo concept DOI `10.5281/zenodo.18439170`) is a pure-Julia suite for empirical and structural macroeconometrics.[^upstream-repo][^upstream-project][^upstream-readme] Requiring Julia 1.13 or newer and licensed under `GPL-3.0-only`, it provides an end-to-end research workflow from typed data transformation, missing-data imputation, econometric estimation, shock identification, and dynamic equilibrium solution to publication-ready tables, static or interactive figures, AEA bibliographic citations, and checksummed replication archives.[^upstream-readme]

The `v2.2.2` codebase is organized into an eleven-pillar `src/` architecture (`core`, `math`, `data`, `timeseries`, `multivariate`, `regression`, `teststat`, `structural`, `io`, `reporting`, and `plotting`) exposing 1,617 exported symbols, three non-exported `public` contract bindings (`MacroEconometricModels.X13`, `MacroEconometricModels.serial_fields`, and `MacroEconometricModels.serial_construct`), and the `MacroEconometricModels.Presets` benchmark model submodule.[^upstream-api] All action families follow a uniform verb-first grammar (`estimate_*`, `identify_*`, `select_*`, `test_*`, `filter_*`, `dgp_*`, `io_*`), while post-estimation analysis dispatches through shared generics (`irf`, `fevd`, `historical_decomposition`, `forecast`, `nowcast`, `report`, `refs`, `plot_result`).[^upstream-api]

Twenty offline benchmark datasets (23 `load_example` keys) and more than thirty synthetic data-generating processes (`dgp_*` and `true_*`) ship inside the package, enabling self-contained empirical replication and Monte Carlo verification without external network dependencies.[^upstream-readme]

# Domain map

| Domain | Source Pillars | Lead Concept & Scope |
|---|---|---|
| Data Architecture | `src/data/` | [Typed Data Containers](data/containers.md), [reversible transforms](data/transforms.md), [panel/cross-section preprocessing](data/preprocessing.md), [outlier & Rubin MI imputation](data/cleaning-imputation.md), and [datasets & DGPs](data/datasets-dgp.md) |
| Univariate Time Series | `src/timeseries/` | [Trend-cycle filters](timeseries/filters.md), [X-13ARIMA-SEATS](timeseries/x13.md), [spectral analysis](timeseries/spectral.md), [ARIMA/SARIMA/ARFIMA](timeseries/arima.md), [state-space & UC](timeseries/statespace.md), [ARCH/GARCH/GARCH-MIDAS](timeseries/garch.md), [stochastic volatility](timeseries/sv.md), [regime switching](timeseries/regime-switching.md), [ARDL/NARDL](timeseries/ardl.md), [MIDAS & cointreg](timeseries/midas-cointreg.md), and [forecast evaluation](timeseries/forecast-evaluation.md) |
| Multivariate Time Series | `src/multivariate/`, `src/timeseries/volatility/mgarch/` | [VAR/QVAR](multivariate/var.md), [BVAR/TVP-VAR/MF-VAR](multivariate/bvar.md), [VECM/SVEC](multivariate/vecm.md), [Panel VAR](multivariate/pvar.md), [economic SVAR](multivariate/svar-economic.md), [statistical SVAR](multivariate/svar-statistical.md), [non-fundamental SVARMA](multivariate/svarma.md), [innovation accounting](multivariate/innovation-accounting.md), [Local Projections](multivariate/local-projections.md), [factor models & GaR](multivariate/factors.md), [FAVAR & nowcasting](multivariate/favar-nowcast.md), and [MGARCH](multivariate/mgarch.md) |
| Regression Econometrics | `src/regression/` | [OLS/WLS & IV](regression/linear-iv.md), [quantile/penalized/robust](regression/quantile-penalized-robust.md), [SUR/3SLS systems](regression/systems.md), [discrete choice & RI logit](regression/discrete-choice.md), [LDV & count models](regression/ldv-count.md), [panel estimators](regression/panel.md), [DiD & RDD causal inference](regression/causal.md), [GMM & SMM](regression/gmm-smm.md), and [nonparametrics](regression/nonparametric.md) |
| Hypothesis Testing | `src/teststat/` | [Unit-root & bubble tests](teststat/unit-root.md), [cointegration tests](teststat/cointegration.md), [structural-break tests](teststat/structural-breaks.md), [panel tests](teststat/panel-tests.md), and [residual & distributional diagnostics](teststat/diagnostics.md) |
| Structural Macroeconomics | `src/structural/` | [`@block`/`@model`/`@agent` DSL & `Presets`](structural/dsl-compiler.md), [perturbation, Epstein-Zin & ABCD](structural/perturbation-abcd.md), [global & OccBin solvers](structural/global-occbin.md), [HANK, DMP & sovereign default](structural/heterogeneous-agents.md), [continuous-time HJB-KFE](structural/continuous-time.md), [OLG](structural/olg.md), [rational inattention & sticky info](structural/rational-inattention.md), [structural estimation](structural/estimation.md), and [policy counterfactuals](structural/counterfactuals.md) |
| Input-Output Economics | `src/io/` | [Classical Leontief/Ghosh, SDA, RAS & environmental IO](io/classical-environmental.md), [MRIO, GVC & official IO loaders](io/mrio-databases.md), and [Baqaee-Farhi nonlinear production networks](io/production-networks.md) |
| Runtime Infrastructure | `src/core/`, `src/math/`, `src/reporting/`, `src/plotting/` | [Core runtime, serialization & provenance](infrastructure/core-runtime.md), [Kalman, optimization & HAC kernels](infrastructure/numerical-kernels.md), [reporting, tidy tables & citations](infrastructure/reporting.md), and [interactive/static graphics engine](infrastructure/plotting.md) |

# Installation and optional extensions

Install from the Julia General registry on Julia 1.13 or newer:[^upstream-readme]

```julia
using Pkg
Pkg.add("MacroEconometricModels")
```

All core estimators and solvers run without optional packages; loading weak-dependency packages unlocks six Julia package extensions:[^upstream-project][^upstream-readme]

| Optional Package(s) | Capability Unlocked |
|---|---|
| `Distributed` | Optional multi-process worker pool backend for DSGE `RWMH`, `HMC`, `NUTS`, `SMC`, `SMC2`, and `determinacy_region` |
| `NonlinearSolve` | External trust-region and Newton-Raphson steady-state backends alongside built-in Dogleg QR |
| `JuMP` + `Ipopt` | Interior-point NLP backend (`solver=:ipopt`) alongside built-in `MadNLPCore` |
| `JuMP` + `PATHSolver` | Mixed complementarity problem solver (`solver=:path`) for complementarity-constrained equilibria |
| `XLSX` | Excel workbook ingestion for official multi-regional input-output (MRIO) tables (`XLSX` `0.13`–`0.14` compatibility; `#1147`) |
| `ZipFile` | Direct ZIP archive extraction for `parse_icio` and delimited ZIP input-output tables |

# Examples

```julia
using MacroEconometricModels

qd  = load_example(:fred_qd)
raw = qd[25:180, ["GDPC1", "GDPCTPI", "PPICMM", "FEDFUNDS"]]
X   = copy(to_matrix(raw))
X[:, 1:3] .= 100.0 .* (log.(X[:, 1:3]) .- log.(X[1:1, 1:3]))
d   = TimeSeriesData(X; varnames=["Real GDP", "GDP Deflator", "Commodity", "Fed Funds"],
                     frequency=Quarterly)

bvar = estimate_bvar(d, 4; prior=:minnesota,
                     hyper=MinnesotaHyperparameters(; tau=0.5),
                     n_draws=300, seed=42)
rest = SVARRestrictions(4; signs=[
    sign_restriction(2, 1, :negative; horizons=0:2),
    sign_restriction(3, 1, :negative; horizons=0:2),
    sign_restriction(4, 1, :positive; horizons=0:2),
])
res_irf = irf(bvar, 20; method=:arias, restrictions=rest, n_rotations=80, seed=42)
report(res_irf)
refs(bvar; format=:bibtex)
save_plot(plot_result(res_irf; ncols=2), "monetary_irf.svg")
```

[^upstream-repo]: MacroEconometricModels.jl v2.2.2 repository
[^upstream-readme]: MacroEconometricModels.jl v2.2.2 README
[^upstream-project]: MacroEconometricModels.jl v2.2.2 Project.toml
[^upstream-api]: MacroEconometricModels.jl v2.2.2 Eleven-Pillar API Reference
