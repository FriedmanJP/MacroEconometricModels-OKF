---
type: Feature
title: "Non-Fundamental SVARMA"
description: "Strong non-Gaussian SVARMA estimation across invertible and non-fundamental Blaschke moving-average root regimes with ordered-Schur shock filtering and fundamentalness or informational-sufficiency tests."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5b436053/src/multivariate/svarma
tags: [svarma, non-fundamental, blaschke, foresight, news-shocks, sufficient-information]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:15:00Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
sources:
  - id: src-svarma
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5b436053/src/multivariate/svarma
    title: "MacroEconometricModels.jl src/multivariate/svarma source"
  - id: manual-svarma
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/docs/src/multivariate/svarma.md
    title: "Non-Fundamental SVARMA manual"
  - id: api-multivariate
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/docs/src/api/multivariate.md
    title: "Multivariate Time Series API reference"
---

When economic agents receive advance news about future fiscal, monetary, or technology fundamentals, the structural moving-average polynomial $\Theta(L)$ frequently carries roots inside the unit circle (companion eigenvalues outside the unit disk), making structural shocks non-fundamental and non-recoverable by any finite-order [reduced-form VAR](var.md) under Gaussianity.[^manual-svarma] `estimate_svarma` exploits independent non-Gaussian shock marginals following Gourieroux, Monfort, and Renne (2020): it initializes from a two-step 2SLS instrumental-variable GMM estimator (`method=:gmm`), enumerates second-order-equivalent moving-average root configurations via `blaschke_representations` (`fundamentalness_regime`), filters stable roots forward and unstable roots backward via ordered real Schur decoupling, and maximizes the root-Jacobian-adjusted pseudo-log-likelihood (`method=:pml`) or parametric log-likelihood (`method=:ml`).[^src-svarma][^manual-svarma]

Before or alongside full SVARMA estimation, two diagnostic hypothesis tests evaluate whether a standard VAR suffers from non-fundamentalness or omitted information.[^manual-svarma] `test_fundamentalness` implements the Chen-Choi-Escanciano higher-moment martingale-difference test checking whether lagged innovations predict nonlinear third- and fourth-order moments of current VAR, SVARMA, or [ARIMA](../timeseries/arima.md) residuals, while `test_sufficient_information` implements the Forni-Gambetti orthogonality test checking whether external principal components from a broad macro panel (or fitted `FactorModel` from [factor models](factors.md)) Granger-cause the residuals.[^src-svarma][^manual-svarma]

Fitted `SVARMAModel` instances subtype `AbstractVARModel`, support `StatsAPI` accessors (`loglikelihood`, `aic`, `bic`, `vcov`, `stderror`), and dispatch directly to `irf`, `fevd`, `report`, `refs`, and `save_model`.[^src-svarma][^api-multivariate] Note that `estimate_svarma` requires a causal (stationary) autoregressive polynomial $\Phi(L)$ and non-unit-circle MA eigenvalues ($||\lambda_m(\Theta)| - 1| > \mathrm{tol}$) so forward/backward real Schur splitting is unique.[^manual-svarma]

# Functions and types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [SVARMAModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svarma/types.jl) | `struct SVARMAModel{T<:AbstractFloat} <: AbstractVARModel` | Fitted strong non-Gaussian `SVARMA(p, q)` storing `Y`, `p`, `q`, `mu`, AR `Phi`, MA `Theta`, impact `C`, `shocks`, MA companion eigenvalues, `regime` (`:fundamental`, `:mixed_nonfundamental`, `:purely_nonfundamental`, `:unit_root`), `gmr_region`, `loglik`, `vcov`, and `se`. |
| [FundamentalnessTestResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svarma/tests.jl) | `struct FundamentalnessTestResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` | Chen-Choi-Escanciano higher-moment martingale-difference test result holding joint `statistic`, bootstrap `pvalue`, per-lag and per-moment breakdowns, `max_lag`, `moments`, and `n_boot`. |
| [SufficientInformationTestResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svarma/tests.jl) | `struct SufficientInformationTestResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` | Forni-Gambetti informational-sufficiency test result storing headline F and HAC Wald `statistic` and Holm-adjusted minimum `pvalue` across `r_grid = 1:r_max` plus full grids across `r` and `p_f` factor lags. |
| [estimate_svarma](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svarma/ml.jl) | `estimate_svarma(Y, p::Int, q::Int=1; method::Symbol=:pml, distribution::Symbol=:student_t, k_iv::Int=p+3, cov_type::Symbol=:auto, max_iter::Int=500, tol::Real=1e-6, n_starts::Int=3, varnames=nothing, shock_names=nothing, rng=Random.default_rng(), seed=nothing) -> SVARMAModel` | Fit a strong non-Gaussian `SVARMA(p, q)` on a matrix or `TimeSeriesData` via `:pml`, `:ml` (`:student_t`, `:mixture_normal_asym`, `:mixture_normal`, `:pearson_iv`, `:pml`, `:skew_normal`), or two-step 2SLS `:gmm` across Blaschke basins. |
| [fundamentalness_regime](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svarma/blaschke.jl) | `fundamentalness_regime(Theta_or_model, [C=nothing]; tol::Real=1e-8) -> NamedTuple` | Inspect MA companion eigenvalues of `Theta` (or `SVARMAModel`) and return `(regime, n_fundamental, n_nonfundamental, eigenvalues, gmr_region)` classifying `:fundamental`, `:mixed_nonfundamental`, `:purely_nonfundamental`, or `:unit_root`. |
| [blaschke_representations](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svarma/blaschke.jl) | `blaschke_representations(Theta_or_model, [C=nothing]; tol::Real=1e-8) -> Vector{NamedTuple}` | Enumerate all second-order-equivalent `(Theta, C, Sigma, regime, n_nonfundamental, eigenvalues, gmr_region)` representations generated by flipping real or complex-conjugate MA roots across the unit circle via Blaschke factors. |
| [test_fundamentalness](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svarma/tests.jl) | `test_fundamentalness(model; max_lag::Int=6, moments::Vector{Symbol}=[:skew, :kurt], n_boot::Int=499, rng=Random.default_rng(), seed=nothing) -> FundamentalnessTestResult` | Test the fundamentalness null hypothesis via higher-moment serial-independence checks on `VARModel`, `SVARMAModel`, or `AbstractARIMAModel` residuals. |
| [test_sufficient_information](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svarma/tests.jl) | `test_sufficient_information(model_or_shocks, X_panel_or_factors; r_max::Int=4, p_f::Int=4) -> SufficientInformationTestResult` | Test whether `p_f` lags of up to `r_max` external principal components Granger-cause VAR residuals or recovered structural shocks. |

# Examples

```julia
using MacroEconometricModels, Random

rng = Xoshiro(20260417)
qd = load_example(:fred_qd)
prod_ts = extract_balanced(apply_tcode(qd[:, ["OPHNFB", "GDPC1"]])["1960Q1" => "2019Q4", :])
Y_prod = 400.0 .* to_matrix(prod_ts)

# Higher-moment fundamentalness test on an approximating VAR(3)
var_approx = estimate_var(Y_prod, 3; varnames=["Productivity", "Output"])
ft = test_fundamentalness(var_approx; max_lag=4, n_boot=99, rng=rng)
report(ft)

# Student-t PML SVARMA(1, 1) across Blaschke root regimes and structural IRFs
svarma = estimate_svarma(Y_prod, 1, 1; method=:pml, distribution=:student_t,
                         n_starts=1, max_iter=500, tol=1e-4,
                         varnames=["Productivity", "Output"],
                         shock_names=["Technology", "Demand"], rng=rng)
reg = fundamentalness_regime(svarma)
report(svarma)
report(irf(svarma, 12))
```

# See also

* [Statistical SVAR Identification](svar-statistical.md) - non-Gaussian ICA, ML, and higher-moment GMM identification for pure autoregressive VARs.
* [Perturbation, Epstein-Zin, and ABCD Invertibility](../structural/perturbation-abcd.md) - structural state-space `poor_mans_invertibility` and `fernandez_villaverde_test` diagnostics for DSGE solutions.
* [FAVAR and Mixed-Frequency Nowcasting](favar-nowcast.md) - factor-augmented VAR remediation when `test_sufficient_information` rejects informational sufficiency.
* [ARIMA, SARIMA, and ARFIMA](../timeseries/arima.md) - univariate ARMA models also accepted by `test_fundamentalness`.
* [Structural Innovation Accounting](innovation-accounting.md) - `irf` dispatch on `SVARMAModel`.

[^src-svarma]: MacroEconometricModels.jl src/multivariate/svarma source
[^manual-svarma]: Non-Fundamental SVARMA manual
[^api-multivariate]: Multivariate Time Series API reference
