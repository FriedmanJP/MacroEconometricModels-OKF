---
type: Feature
title: "Bundled Benchmark Datasets and Synthetic Data Generators"
description: "Offline loader for twenty curated macroeconomic, panel, cross-sectional, and input-output datasets alongside reproducible univariate, multivariate, factor, and causal data-generating processes with analytic population truths."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/data/dgp
tags: [data, datasets, benchmarks, fred-md, fred-qd, dgp, simulation, monte-carlo]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:00:36Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:21:58Z" }
sources:
  - id: src-dgp
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/data/dgp
    title: "MacroEconometricModels.jl src/data/dgp directory"
  - id: src-examples
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/examples.jl
    title: "MacroEconometricModels.jl src/data/examples.jl source"
  - id: manual-macro-datasets
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/data/macroeconomic_datasets.md
    title: "Macroeconomic Benchmark Datasets manual page"
  - id: manual-panel-datasets
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/data/panel_datasets.md
    title: "Panel Benchmark Datasets manual page"
  - id: manual-dgp-ts
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/data/dgp_time_series.md
    title: "Time Series Data Generators manual page"
  - id: manual-dgp-mv
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/data/dgp_multivariate.md
    title: "Multivariate System Generators manual page"
  - id: manual-dgp-cs
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/data/dgp_cross_sectional.md
    title: "Cross-Sectional Causal Generators manual page"
---

Twenty offline empirical benchmark datasets (exposed through 23 `load_example` keys) ship inside the package's `data/` TOML archive and materialize directly into [typed data containers](containers.md) or [input-output tables](../io/classical-environmental.md) with populated calendar dates, FRED transformation codes, variable descriptions, satellite extensions, and verified AEA bibliographic keys (`refs`).[^src-examples][^manual-macro-datasets][^manual-panel-datasets] The catalog spans eight macroeconomic time-series archives (`:fred_md`, `:fred_qd`, `:frb_daily`, `:us_nsa` / `:us_nsa_q`, `:mp_shocks`, `:denmark`, `:gnp_hamilton`, `:nile`), five longitudinal panels (`:pwt`, `:ddcg`, `:mpdta`, `:grunfeld`, `:nls_wages`), four microeconometric cross-sections (`:head_start_rd`, `:us_counties`, `:mroz`, `:stackloss`), and three input-output benchmarks (`:bea_io` / `:bea_io_2017` / `:bea_io_2022`, `:wiod_mrio`, and legacy two-sector `:wiot`), resolving paths dynamically at runtime via `pkgdir` or `MEMS_DATA_DIR` while preserving published missing observations as `NaN` rather than zero-filling.[^manual-macro-datasets][^manual-panel-datasets]

For Monte Carlo validation and finite-sample power studies, `src/data/dgp/` provides 36 reproducible synthetic data-generating processes (`dgp_*`) across univariate ARIMA/SARIMA, trend-cycle, spectral, state-space, unit-root null/alternative pairs, GARCH/SV/MIDAS volatility, regime switching, Gaussian/non-Gaussian/heteroskedastic VAR and non-fundamental SVARMA, VECM/ARDL/NARDL/PMG/Panel VAR, static/dynamic/mixed-frequency/quantile/infinite-GDFM factor panels, local projections, structural DSGE observables, and 15 cross-sectional designs plus panel, staggered-DiD, propensity-score, HAC, and IV/GMM microeconometric generators.[^src-dgp][^manual-dgp-ts][^manual-dgp-mv][^manual-dgp-cs]

Every `dgp_*` generator accepts an explicit `AbstractRNG` or integer `seed` (instantiating a local `Xoshiro` stream without mutating Julia's global RNG), discards stationary `burn` periods from ergodic initial conditions, and returns `NamedTuple`s pairing simulated observables with true latent states and structural parameters.[^manual-dgp-ts] Eight closed-form analytic truth functions (`true_arma_spectrum`, `true_lyapunov_gamma0`, `true_var_irf`, `true_var_fevd`, `true_var_hd`, `true_mm_aggregate`, `true_logit_ame`, `true_probit_ame`) compute exact population targets directly from structural matrices to benchmark [innovation accounting](../multivariate/innovation-accounting.md) and discrete-choice marginal effects without simulation noise; note that passing `year` to non-IO datasets or conflicting `frequency` keywords to fixed-cadence datasets in `load_example` raises `ArgumentError`.[^manual-macro-datasets][^manual-dgp-mv][^manual-dgp-cs]

# Functions and types

## Dataset loader, frequency constants, and analytic population truths

| Symbol | Signature / Definition | Role |
|---|---|---|
| [load_example](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/examples.jl) | `load_example(name::Symbol; year=nothing, frequency=nothing) -> Union{AbstractMacroData,IOData}` | Load any bundled offline macro, panel, cross-section, or IO/MRIO benchmark dataset with full metadata and `source_refs`. |
| [Daily](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl) | `Daily::Frequency` | Daily observation frequency enum instance (used on business-day financial series such as `:frb_daily`). |
| [Monthly](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl) | `Monthly::Frequency` | Monthly observation frequency enum instance (used on `:fred_md` and monthly `:us_nsa`). |
| [Mixed](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl) | `Mixed::Frequency` | Mixed-frequency enum instance for containers combining series observed at different sampling intervals. |
| [true_arma_spectrum](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_truth.jl) | `true_arma_spectrum(phi, theta, sigma, freqs) -> Vector{Float64}` | Evaluate the exact theoretical ARMA power spectral density on angular frequency grid `freqs` in $[0, \pi]$. |
| [true_lyapunov_gamma0](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_var.jl) | `true_lyapunov_gamma0(A, Sigma) -> Matrix{Float64}` | Solve the discrete Lyapunov equation $(I - A \otimes A)^{-1}\operatorname{vec}(\Sigma)$ for the stationary VAR(1) covariance $\Gamma_0$. |
| [true_var_irf](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_var.jl) | `true_var_irf(A, B0, H) -> Array{Float64,3}` | Compute exact structural MA($\infty$) impulse-response matrices $\Theta_h = \Phi_h B_0$ as an $H \times n \times n$ array across `H >= 1` horizons $0:H-1$, matching `size(irf(var_model, H).values)`. |
| [true_var_fevd](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_var.jl) | `true_var_fevd(A, B0, H) -> Array{Float64,3}` | Compute exact population forecast error variance decomposition shares as an $H \times n \times n$ array across `H >= 1` horizons $0:H-1$. |
| [true_var_hd](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_var.jl) | `true_var_hd(A, B0, eps; c=nothing) -> Array{Float64,3}` | Compute exact structural shock historical contributions from companion dynamics and structural innovations `eps`. |
| [true_mm_aggregate](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_truth.jl) | `true_mm_aggregate(F, Lambda_Q; weights=[1.0, 2.0, 3.0, 2.0, 1.0]) -> Matrix{Float64}` | Apply the Mariano-Murasawa five-month triangular aggregation filter to latent monthly factors `F` and loadings `Lambda_Q`. |
| [true_logit_ame](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_truth.jl) | `true_logit_ame(X, beta) -> Vector{Float64}` | Evaluate closed-form population average marginal effects $N^{-1}\sum_i \Lambda(x_i'\beta)(1-\Lambda(x_i'\beta))\beta$ for binary logit. |
| [true_probit_ame](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_truth.jl) | `true_probit_ame(X, beta) -> Vector{Float64}` | Evaluate closed-form population average marginal effects $N^{-1}\sum_i \phi(x_i'\beta)\beta$ for binary probit. |

## Univariate, volatility, and regime-switching generators

| Symbol | Signature / Definition | Role |
|---|---|---|
| [dgp_arima](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_univariate.jl) | `dgp_arima(rng=default_rng(); phi=[], theta=[], d=0, Phi=[], Theta=[], s=0, c=0.0, sigma=1.0, T=500, burn=200, seed=nothing)` | Simulate ARIMA($p,d,q$) and multiplicative seasonal SARIMA($p,d,q$)($P,D,Q$)$_s$ processes after discarding `burn` draws. |
| [dgp_trend_cycle](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_univariate.jl) | `dgp_trend_cycle(rng=default_rng(); trend=:rw, drift=0.1, period=16.0, rho=0.9, sigma_trend=0.3, sigma_cycle=1.0, sigma_noise=0.2, T=400, seed=nothing)` | Simulate observed series with known random-walk or deterministic trend and damped trigonometric AR(2) cycle components. |
| [dgp_ar2_peak](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_univariate.jl) | `dgp_ar2_peak(rng=default_rng(); period=8.0, modulus=0.9, sigma=1.0, T=1000, burn=200, seed=nothing)` | Simulate a complex-root AR(2) process with a sharp spectral peak at `period` paired with its exact theoretical spectrum. |
| [dgp_lagged_pair](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_univariate.jl) | `dgp_lagged_pair(rng=default_rng(); d=3, gain=2.0, T=1000, burn=200, seed=nothing)` | Simulate a bivariate lead-lag transfer system $y_t = \text{gain} \cdot x_{t-d} + \varepsilon_t$ for cross-spectrum coherence and phase testing. |
| [dgp_state_space](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_univariate.jl) | `dgp_state_space(rng=default_rng(); Z=[1.0;;], H=[0.5;;], T_mat=[0.9;;], Q=[0.5;;], d=nothing, c=nothing, a1=nothing, T=300, seed=nothing)` | Simulate linear-Gaussian state-space trajectories returning observed `y` and true latent state matrix `x`. |
| [dgp_unit_root_pair](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_univariate.jl) | `dgp_unit_root_pair(rng=default_rng(); kind=:adf, T=200, phi=0.5, break_at=0.5, deterministic=:constant, rho=0.9, N=20, csd=false, seed=nothing)` | Generate matched null (`h0`) and alternative (`h1`) series across 13 unit-root, break, seasonal, explosive, cointegration, and panel test designs. |
| [dgp_garch_family](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_volatility.jl) | `dgp_garch_family(rng=default_rng(); kind=:garch, omega=0.02, alpha=0.08, beta=0.88, gamma=0.06, delta=1.5, d=0.4, theta=-0.05, mu=0.0, dist=:normal, nu=8.0, T=3000, burn=500, seed=nothing)` | Simulate returns `y` and latent variance `h` across 9 ARCH/GARCH/EGARCH/GJR/APARCH/IGARCH/CGARCH/FIGARCH/FIEGARCH specifications. |
| [dgp_sv](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_volatility.jl) | `dgp_sv(rng=default_rng(); mu=-0.5, phi=0.95, sigma_eta=0.2, rho_lev=0.0, nu=Inf, T=1500, burn=200, seed=nothing)` | Simulate log-AR(1) stochastic volatility returns with optional leverage correlation `rho_lev` and Student-$t$ tails `nu`. |
| [dgp_midas](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_volatility.jl) | `dgp_midas(rng=default_rng(); m=3, K=12, T=200, theta=[-0.5], kind=:expalmon, beta=1.0, rho=0.5, sigma=0.5, seed=nothing)` | Simulate mixed-data sampling regressions with exponential Almon or Beta lag weights `w_true`. |
| [dgp_regime_switching](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_regime.jl) | `dgp_regime_switching(rng=default_rng(); kind=:ms, T=600, burn=100, mu=(-1.0, 3.0), phi=0.4, sigma=0.6, P=[0.9 0.1; 0.15 0.85], phi_lo=0.8, phi_hi=0.3, c=0.0, d=1, gamma=3.0, c_lo=0.0, c_hi=0.0, seed=nothing)` | Simulate Markov-switching (`:ms`), threshold (`:setar`), and smooth-transition (`:lstar`, `:estr`) autoregressive trajectories. |

## Multivariate, factor, structural, and causal generators

| Symbol | Signature / Definition | Role |
|---|---|---|
| [dgp_var](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_var.jl) | `dgp_var(rng=default_rng(); A=..., B0=nothing, Sigma=nothing, c=nothing, T=500, burn=200, seed=nothing)` | Simulate a Gaussian reduced-form or structural VAR returning `(Y, eps, A, Sigma, B0, c)`. |
| [dgp_nongaussian_var](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_svar_nongauss.jl) | `dgp_nongaussian_var(rng=default_rng(); A=..., B0=..., dist=:student_t, nu=5.0, T=1000, burn=200, seed=nothing)` | Simulate an SVAR driven by independent structural shocks (`:normal`, `:student_t`, `:laplace`, `:mixture`, `:skew`) for ICA/ML identification. |
| [dgp_heteroskedastic_var](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_svar_nongauss.jl) | `dgp_heteroskedastic_var(rng=default_rng(); A=..., B0=..., kind=:markov, Lambda=..., T=1000, burn=200, P=[0.95 0.05; 0.05 0.95], garch_a=0.1, garch_b=0.85, gamma=5.0, break_at=0.5, seed=nothing)` | Simulate an SVAR with time-varying volatility regimes (`:markov`, `:garch`, `:smooth`, `:external`) for heteroskedastic identification. |
| [dgp_ssvarma](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_svar_nongauss.jl) | `dgp_ssvarma(rng=default_rng(); T=400, mu=nothing, Phi=nothing, Theta=nothing, C=nothing, dist=:student_t, nu=5.0, skew=0.0, burn=200, tol=1e-8, seed=nothing)` | Simulate causal or non-fundamental structural VARMA($p,q$) systems with non-Gaussian shocks and MA root classification. |
| [dgp_vecm](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_cointegration.jl) | `dgp_vecm(rng=default_rng(); alpha=[-0.3, 0.1, 0.0], beta=[1.0, -1.0, 0.0], Gamma=..., mu=nothing, Sigma=nothing, T=400, burn=200, seed=nothing)` | Simulate cointegrated $I(1)$ vector error-correction systems with planted adjustment speeds `alpha` and cointegrating vectors `beta`. |
| [dgp_cointreg](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_cointegration.jl) | `dgp_cointreg(rng=default_rng(); beta=[2.0, -1.0], T=500, endog_rho=0.7, sigma_u=1.0, spurious=false, seed=nothing)` | Simulate single-equation cointegrated regressions with regressor endogeneity (or spurious independent random walks) for FM-OLS/DOLS/CCR. |
| [dgp_panel_var](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_cointegration.jl) | `dgp_panel_var(rng=default_rng(); A1=[0.8 0.15; 0.05 0.7], N=30, T=25, mu_sd=1.0, Sigma=nothing, burn=50, seed=nothing)` | Simulate dynamic multi-entity Panel VAR(1) datasets with entity fixed effects for FD-GMM and System-GMM benchmarks. |
| [dgp_ardl](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_cointegration.jl) | `dgp_ardl(rng=default_rng(); phi=0.6, beta0=0.8, beta1=0.4, rho_x=0.7, c=0.5, T=300, burn=100, seed=nothing)` | Simulate ARDL(1, 1) dynamic regressions with exact long-run multiplier `theta = (beta0 + beta1) / (1 - phi)`. |
| [dgp_nardl](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_cointegration.jl) | `dgp_nardl(rng=default_rng(); phi=0.6, beta_pos=0.9, beta_neg=0.3, rho_x=0.7, T=300, burn=100, seed=nothing)` | Simulate nonlinear ARDL processes with asymmetric positive and negative partial-sum long-run multipliers. |
| [dgp_pmg](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_cointegration.jl) | `dgp_pmg(rng=default_rng(); theta=1.5, N=20, T=50, homogeneous=true, burn=50, seed=nothing)` | Simulate dynamic heterogeneous panels with common (`homogeneous=true`) or group-specific long-run slopes for PMG/MG/DFE testing. |
| [dgp_dynamic_factors](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_factors.jl) | `dgp_dynamic_factors(rng=default_rng(); A=[0.6 0.15; 0.1 0.5], Lambda=nothing, r=2, p=1, N=40, T=400, Sigma_F=nothing, idio=:iid, idio_ar=0.5, idio_sd=1.0, signal_share=0.7, blocks=nothing, burn=200, seed=nothing)` | Simulate large-panel dynamic factor models calibrated via the Lyapunov equation to exact population `signal_share`. |
| [dgp_mixed_frequency_panel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_factors.jl) | `dgp_mixed_frequency_panel(rng=default_rng(); A=[0.7 0.1; 0.05 0.6], Lambda_M=nothing, Lambda_Q=nothing, r=2, nM=10, nQ=2, T=240, idio_ar=0.0, blocks=nothing, ragged=0, ragged_target=false, burn=200, seed=nothing)` | Simulate monthly/quarterly Mariano-Murasawa nowcasting panels with configurable trailing `ragged` missing masks. |
| [dgp_quantile_factors](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_factors.jl) | `dgp_quantile_factors(rng=default_rng(); T=200, N=80, location_factors=1, scale_factors=1, asym_factors=0, nu=2.0, idio_scale=1.0, loadings_scale=1.0, r=nothing, seed=nothing)` | Simulate Chen-Dolado-Gonzalo quantile factor panels with location, scale, and asymmetric tail factors. |
| [dgp_qfavar](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_factors.jl) | `dgp_qfavar(rng=default_rng(); T=250, N=40, r=2, p=1, n_key=1, nu=4.0, tail_amplification=1.5, burn=100, seed=nothing)` | Simulate Quantile FAVAR macro-financial systems with lower-tail shock amplification and true quantile IRFs. |
| [dgp_infinite_gdfm](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_gdfm.jl) | `dgp_infinite_gdfm(rng=default_rng(); T=200, N=50, q=2, a_coef=0.5, b_coef=0.3, n_permanent=0, signal_share=0.75, idio_ar=0.0, burn=100, seed=nothing)` | Simulate infinite-dimensional rational-filter Generalized Dynamic Factor Models with optional $I(1)$ common trends. |
| [dgp_mgarch](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_volatility.jl) | `dgp_mgarch(rng=default_rng(); kind=:ccc, n_vars=2, T=1000, R=..., a=0.05, b=0.9, C=nothing, A=nothing, B=nothing, burn=200, seed=nothing)` | Simulate multivariate `:ccc`, `:dcc`, or `:bekk` conditional covariance trajectories `(Y, H, R)`. |
| [dgp_lp_iv](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_lp.jl) | `dgp_lp_iv(rng=default_rng(); T=400, pi1=1.5, theta=1.0, seed=nothing)` | Simulate instrumental-variable local projection systems with external shock instrument `Z` and first-stage strength `pi1`. |
| [dgp_state_dependent_var](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_lp.jl) | `dgp_state_dependent_var(rng=default_rng(); A_exp=[0.8 0.1; 0.0 0.6], A_rec=[0.3 0.0; 0.1 0.2], B0=..., gamma=3.0, T=2000, burn=200, H=12, seed=nothing)` | Simulate smooth logistic expansion/recession VAR dynamics paired with exact $(H + 1) \times n \times n$ regime impulse responses `irf_exp` and `irf_rec` (`h = 0:H`). |
| [dgp_pce_draws](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_gmm.jl) | `dgp_pce_draws([rng,] ce_point; sd=0.1, corr=0.0, n_draws=500, seed=nothing)` | Simulate posterior parameter or certainty-equivalence draw clouds centered at `ce_point`. |
| [dgp_dsge_observed](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_gmm.jl) | `dgp_dsge_observed([rng,] y_clean; H=nothing, trends=nothing, seed=nothing)` | Add Gaussian measurement noise `H` and deterministic trends to clean simulated DSGE state/observable paths. |
| [dgp_cross_section](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_regression.jl) | `dgp_cross_section(rng=default_rng(); kind=:ols, beta=[1.0, 0.5], N=1000, hetero=false, cluster_rho=0.5, G=50, endog_rho=0.6, pi1=1.0, overid_k=2, invalid_k=0, cutpoints=..., dispersion=1.5, censor=0.0, select_rho=0.5, iia_rho=0.0, seed=nothing)` | Simulate 15 cross-sectional designs (`:ols`, `:hc`, `:cluster`, `:iv`, `:logit`, `:probit`, `:ordered`, `:mlogit`, `:poisson`, `:nb`, `:tobit`, `:truncreg`, `:heckman`, `:qreg`, `:rdd`). |
| [dgp_panel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_regression.jl) | `dgp_panel(rng=default_rng(); N=200, T=20, beta=[1.0, 0.5], sigma_u=1.0, sigma_e=1.0, corr_alpha_x=0.0, rho_ar=0.0, common_shock=false, hetero=false, dynamic_rho=0.0, kind=:linear, seed=nothing)` | Simulate linear or binary longitudinal panels with Mundlak correlated unit effects, AR(1) errors, common shocks, and dynamic lags. |
| [dgp_staggered_did](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_regression.jl) | `dgp_staggered_did(rng=default_rng(); cohorts=[6, 11, 16], tau=..., never_treated_share=0.3, N=300, T=25, violate_pt=0.0, covariate_effect=0.0, cluster_rho=0.0, seed=nothing)` | Simulate staggered-adoption DiD panels returning `df` plus exact population `att_by_event_time`, `att_by_cohort`, and `overall_att`. |
| [dgp_propensity](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_lp.jl) | `dgp_propensity(rng=default_rng(); beta_ps=[0.5, 0.3], tau=1.0, gamma_y=[0.7, -0.4], confounding=true, N=2000, seed=nothing)` | Simulate confounded binary-treatment outcomes with exact propensity scores `ps` and treatment effect `tau` for IPW/AIPW benchmarks. |
| [dgp_hac](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_lp.jl) | `dgp_hac(rng=default_rng(); rho=0.5, T=2000, k=1, x_first=false, seed=nothing)` | Simulate AR(1)-disturbance regressions with exact analytical long-run variance $1 / (1 - \rho)^2$ for Newey-West/VARHAC validation. |
| [dgp_gmm](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/dgp/dgp_gmm.jl) | `dgp_gmm(rng=default_rng(); kind=:iv, beta=[1.0, 0.5], N=1000, hetero=true, overid_k=2, invalid_k=0, pi1=1.0, seed=nothing)` | Simulate overidentified heteroskedastic linear IV/GMM samples with `overid_k` excluded instruments of which the trailing `invalid_k` are correlated with the structural error. |

# Examples

```julia
using MacroEconometricModels, Random

# Load bundled US federal FRED-MD and BEA 2022 IO benchmarks offline
md  = load_example(:fred_md)
bea = load_example(:bea_io; year=2022)
refs(md; format=:text)

# Simulate a structural VAR and compare estimated Cholesky IRF against population truth
rng = Xoshiro(2026)
sim = dgp_var(rng; T=400, burn=200)
fit = estimate_var(TimeSeriesData(sim.Y; varnames=["y1", "y2", "y3"], frequency=Quarterly), 1)
ir_est  = irf(fit, 8; method=:cholesky, ci_method=:none)
ir_true = true_var_irf(sim.A, sim.B0, 8)
report(ir_est)
```

# See also

* [Typed Data Containers and Tabular Interoperability](containers.md) - `TimeSeriesData`, `PanelData`, and `CrossSectionData` containers returned by `load_example`.
* [Classical Leontief and Ghosh Models, Linkages, Balancing, SDA, and EEIO](../io/classical-environmental.md) - `IOData` analyses consuming `load_example(:bea_io)` and `load_example(:wiod_mrio)`.
* [Reduced-Form and Quantile Vector Autoregression](../multivariate/var.md) - VAR estimators benchmarked against `dgp_var` and `true_var_irf`.
* [Publication Tables, Tidy Result Extraction, and Runtime Citations](../infrastructure/reporting.md) - `refs` rendering dataset and method citations attached via `source_refs`.

[^src-dgp]: MacroEconometricModels.jl src/data/dgp directory
[^src-examples]: MacroEconometricModels.jl src/data/examples.jl source
[^manual-macro-datasets]: Macroeconomic Benchmark Datasets manual page
[^manual-panel-datasets]: Panel Benchmark Datasets manual page
[^manual-dgp-ts]: Time Series Data Generators manual page
[^manual-dgp-mv]: Multivariate System Generators manual page
[^manual-dgp-cs]: Cross-Sectional Causal Generators manual page
