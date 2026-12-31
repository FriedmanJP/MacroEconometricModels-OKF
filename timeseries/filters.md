---
type: Feature
title: "Trend-Cycle Filters"
description: "Decompose univariate macroeconomic time series into trend and cyclical components via Hodrick-Prescott, Phillips-Shi boosted HP, Hamilton regression, Baxter-King band-pass, and Beveridge-Nelson filters."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/timeseries/filters
tags: [time-series, filters, trend-cycle, hodrick-prescott, hamilton-filter, baxter-king, beveridge-nelson]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T08:59:45Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:23:03Z" }
sources:
  - id: src-filters
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/timeseries/filters
    title: "MacroEconometricModels.jl src/timeseries/filters source"
  - id: manual-hp
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/timeseries/hp_filter.md
    title: "Hodrick-Prescott Filtering manual"
  - id: manual-hamilton
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/timeseries/hamilton_filter.md
    title: "Hamilton Regression Filter manual"
  - id: manual-bn
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/timeseries/beveridge_nelson.md
    title: "Beveridge-Nelson Decomposition manual"
  - id: manual-bp
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/timeseries/bandpass_filters.md
    title: "Band-Pass Filtering manual"
  - id: api-timeseries
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/timeseries.md
    title: "Univariate Time Series API reference"
---

The trend-cycle filtering module decomposes univariate macroeconomic series into permanent trend and stationary cyclical components across penalized-smoothing, linear-projection, moving-average band-pass, and model-based stochastic-trend paradigms.[^src-filters][^api-timeseries] `filter_hp` solves the symmetric pentadiagonal Hodrick-Prescott system `(I + lambda D_2' D_2) tau = y` in `O(T)` time and memory via a pure-Julia banded `LDL'` factorization that accumulates in at least `Float64` precision to avoid cancellation at large monthly penalties (`lambda = 129600`) while preserving `BigFloat` precision.[^src-filters][^manual-hp] When persistent drift or structural breaks leave unit-root behavior in a single-pass HP residual, `filter_boosted_hp` iterates the high-pass operator `(I - S)^m` under the Phillips-Shi BIC stopping rule (`stopping=:bic`), an Augmented Dickey-Fuller stationarity check (`stopping=:adf`, which requires `T_obs >= 20` and throws `ArgumentError` on shorter samples; `:bic` and `:fixed` require `T_obs >= 3`), or a fixed iteration count (`stopping=:fixed`).[^src-filters][^manual-hp]

For researchers avoiding two-sided endpoint smoothing, `filter_hamilton` implements Hamilton's (2018) one-sided OLS projection of `y_{t+h}` on `[1, y_t, ..., y_{t-p+1}]` via column-pivoted QR factorization, while `filter_beveridge_nelson` separates `I(1)` series into a random-walk-with-drift permanent component and a transitory cycle via either classic ARIMA `MA(infinity)` `psi`-weights (`method=:arima`, paired with [ARIMA, SARIMA, and ARFIMA Models](arima.md)) or the Morley-Nelson-Zivot correlated unobserved-components Kalman smoother (`method=:statespace`, which handles exact constant or linear-trend series analytically with `trend = y`, `cycle = 0`, `drift = mean(diff(y))`, and `long_run_multiplier = 1`, and returns the same zero-cycle fallback if variance parameters unpack as non-finite or non-positive).[^src-filters][^manual-hamilton][^manual-bn] In the frequency domain, `filter_baxter_king` constructs zero-sum symmetric moving-average weights isolating oscillation periods `[pl, pu]`, complementing the FFT brick-wall `filter_bandpass` (which preserves the DC mean when `f_low == 0` and forwards `dates`) and filter `transfer_function` diagnostics in [Autocorrelation and Spectral Analysis](spectral.md) (`BandpassFilterResult` is defined alongside the time-domain result structs).[^src-filters][^manual-bp]

Every filter accepts either a real `AbstractVector` or a single-variable [Typed Data Containers](../data/containers.md) `TimeSeriesData` object, and multi-column containers can be filtered in bulk through `apply_filter` alongside unified `trend` and `cycle` accessors in [Data Transformations and Filtering](../data/transforms.md).[^manual-hp] All result types subtype `AbstractFilterResult` and dispatch to `report`, `plot_result`, and `Tables.jl` column extraction.[^manual-hp] Note that `filter_hamilton` trims `h + p - 1` leading observations (`valid_range = (h + p):T_obs`) and `filter_baxter_king` trims `K` observations at each boundary (`valid_range = (K + 1):(T_obs - K)`), whereas `filter_hp`, `filter_boosted_hp`, `filter_beveridge_nelson`, and `filter_bandpass` preserve full sample length `T_obs`.[^src-filters]

# Functions and types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [HPFilterResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/filters/types.jl) | `HPFilterResult{T<:AbstractFloat} <: AbstractFilterResult` (`trend`, `cycle`, `lambda`, `T_obs`, `dates`) | Full-sample Hodrick-Prescott decomposition container |
| [BoostedHPFilterResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/filters/types.jl) | `BoostedHPFilterResult{T<:AbstractFloat} <: AbstractFilterResult` (`trend`, `cycle`, `lambda`, `iterations`, `stopping`, `bic_path`, `adf_pvalues`, `T_obs`, `dates`) | Iterated Phillips-Shi boosted HP result with BIC and ADF stopping diagnostics |
| [HamiltonFilterResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/filters/types.jl) | `HamiltonFilterResult{T<:AbstractFloat} <: AbstractFilterResult` (`trend`, `cycle`, `beta`, `h`, `p`, `T_obs`, `valid_range`, `dates`) | One-sided Hamilton (2018) projection result over `valid_range = (h+p):T_obs` |
| [BeveridgeNelsonFilterResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/filters/types.jl) | `BeveridgeNelsonFilterResult{T<:AbstractFloat} <: AbstractFilterResult` (`trend`, `cycle`, `drift`, `long_run_multiplier`, `arima_order`, `T_obs`, `dates`) | Permanent/transitory `I(1)` decomposition result with drift and long-run multiplier `psi(1)` |
| [BaxterKingFilterResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/filters/types.jl) | `BaxterKingFilterResult{T<:AbstractFloat} <: AbstractFilterResult` (`cycle`, `trend`, `weights`, `pl`, `pu`, `K`, `T_obs`, `valid_range`, `dates`) | Symmetric finite-MA band-pass result over `valid_range = (K+1):(T_obs-K)` |
| [BandpassFilterResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/filters/types.jl) | `BandpassFilterResult{T<:AbstractFloat} <: AbstractFilterResult` (`trend`, `cycle`, `f_low`, `f_high`, `T_obs`, `dates`) | Result container returned by FFT ideal band-pass filtering (`filter_bandpass`) |
| [filter_hp](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/filters/hp.jl) | `filter_hp(y; lambda=1600.0, dates=nothing) -> HPFilterResult` | Penalized second-difference smoother (`lambda = 6.25` annual, `1600` quarterly, `129600` monthly) |
| [filter_boosted_hp](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/filters/boosted_hp.jl) | `filter_boosted_hp(y; lambda=1600.0, stopping=:bic, max_iter=100, alpha=0.05, dates=nothing) -> BoostedHPFilterResult` | Phillips-Shi (2021) boosted HP filter with `:bic`, `:adf` (`T_obs >= 20`), or `:fixed` stopping rules |
| [filter_hamilton](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/filters/hamilton.jl) | `filter_hamilton(y; h=8, p=4, dates=nothing) -> HamiltonFilterResult` | Hamilton (2018) `h`-step-ahead `p`-lag OLS detrending projection (`T_obs >= h + 2p`) |
| [filter_beveridge_nelson](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/filters/beveridge_nelson.jl) | `filter_beveridge_nelson(y; method=:arima, p=:auto, q=:auto, max_terms=500, cycle_order=2, dates=nothing) -> BeveridgeNelsonFilterResult` | Beveridge-Nelson (1981) ARIMA or Morley-Nelson-Zivot (2003) correlated UC decomposition |
| [filter_baxter_king](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/filters/baxter_king.jl) | `filter_baxter_king(y; pl=6, pu=32, K=12, dates=nothing) -> BaxterKingFilterResult` | Baxter-King (1999) zero-sum symmetric band-pass filter passing periods `[pl, pu]` |

# Examples

```julia
using MacroEconometricModels

qd = load_example(:fred_qd)
y_gdp = 100.0 .* log.(filter(isfinite, qd[:, "GDPC1"]))

r_hp  = filter_hp(y_gdp; lambda=1600.0)
r_bhp = filter_boosted_hp(y_gdp; lambda=1600.0, stopping=:bic)
r_ham = filter_hamilton(y_gdp; h=8, p=4)
r_bk  = filter_baxter_king(y_gdp; pl=6, pu=32, K=12)
r_bn  = filter_beveridge_nelson(y_gdp; method=:statespace, cycle_order=2)

tau, cyc = trend(r_bhp), cycle(r_bhp)
report(r_bhp)
```

# See also

* [Data Transformations and Filtering](../data/transforms.md) - provides `trend`, `cycle`, and multi-column `apply_filter` dispatch over `TimeSeriesData` and `PanelData`.
* [X-13ARIMA-SEATS Seasonal Adjustment](x13.md) - removes seasonal and calendar fluctuations via `filter_x13` and `X13FilterResult`.
* [Autocorrelation and Spectral Analysis](spectral.md) - implements `filter_bandpass` (returning `BandpassFilterResult`) and `transfer_function` gain/phase curves for `:hp`, `:baxter_king`, and `:hamilton`.
* [Linear-Gaussian State-Space and Unobserved Components Models](statespace.md) - estimates structural trend-cycle and seasonal unobserved-components models via `StateSpaceModel`.
* [Unit-Root and Bubble Tests](../teststat/unit-root.md) - supplies `test_adf` stationarity diagnostics used in `filter_boosted_hp(; stopping=:adf)`.

[^src-filters]: MacroEconometricModels.jl src/timeseries/filters source
[^manual-hp]: Hodrick-Prescott Filtering manual
[^manual-hamilton]: Hamilton Regression Filter manual
[^manual-bn]: Beveridge-Nelson Decomposition manual
[^manual-bp]: Band-Pass Filtering manual
[^api-timeseries]: Univariate Time Series API reference
