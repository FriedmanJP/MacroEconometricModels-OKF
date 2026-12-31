---
type: Feature
title: "Autocorrelation and Spectral Analysis"
description: "Estimate sample autocorrelations, cross-correlations, nonparametric and parametric spectral densities, cross-spectra, filter transfer functions, ideal band-pass decompositions, and frequency-domain white-noise tests."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/timeseries/spectral
tags: [time-series, spectral-analysis, autocorrelation, periodogram, welch, cross-spectrum, bandpass]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T08:59:45Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:23:03Z" }
sources:
  - id: src-spectral
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/timeseries/spectral
    title: "MacroEconometricModels.jl src/timeseries/spectral source"
  - id: manual-acf
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/timeseries/autocorrelation.md
    title: "Autocorrelation Analysis manual"
  - id: manual-spectral
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/timeseries/spectral_density.md
    title: "Spectral Density Estimation manual"
  - id: manual-cross
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/timeseries/cross_spectral.md
    title: "Cross-Spectral Analysis manual"
  - id: api-timeseries
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/timeseries.md
    title: "Univariate Time Series API reference"
---

The spectral and time-domain correlation module characterizes second-order dependence and cyclical variance across lags and angular frequencies `omega in [0, pi]`.[^src-spectral][^api-timeseries] In the time domain, `acf`, `pacf` (via Levinson-Durbin recursion with `abs(den) <= 10 * eps(T)` or demeaned, unit-scaled column-pivoted QR OLS regression), `acf_pacf`, and `ccf` demean and prescale inputs by `maximum(abs, yd)` with scale-relative constant guards (`<= 10 * eps(T) * max(maximum(abs, y), floatmin(T))`) for exact scale invariance, returning `ACFResult` containers populated with white-noise confidence half-widths (`conf_level = 0.68` by default) and cumulative Ljung-Box `Q`-statistics from `acf` and `acf_pacf` (`pacf` and `ccf` leave `q_stats` zeroed and `q_pvalues` at `1`).[^src-spectral][^manual-acf] In the frequency domain, `periodogram` computes tapered FFT periodograms across eight data windows (`:rectangular`, `:bartlett`, `:hann`, `:hanning`, `:hamming`, `:blackman`, `:tukey`, `:flat_top`), while `spectral_density` provides three consistent estimators: Welch overlapping-segment averaging with Percival-Walden overlap-adjusted equivalent degrees of freedom and default `segment_length = clamp(round(Int, 2 * n^(2/3)), min(16, n), max(min(16, n), n ÷ 2))` (`method=:welch`, rejecting negative `segment_length` and zero-energy windows), Daniell kernel smoothing excluding the demeaned zero DC ordinate (`raw[1]`) with per-frequency Satterthwaite exact boundary DOF (accounting for Nyquist weight `d_j = 1` when `n` is even and `2` otherwise; `method=:smoothed`), and Burg reflection-coefficient autoregressive spectra with AIC order selection, scale-relative denominator floor, and `n_freq >= 1` validation (`method=:ar`).[^src-spectral][^manual-spectral]

For bivariate lead-lag and co-movement analysis, `cross_spectrum` demeans and prescales `x` and `y` for scale-invariant coherence, gain, and phase (rescaling `co_spectrum`/`quad_spectrum` by `xmax * ymax` and `gain` by `ymax / xmax`) via Welch segment averaging with the same `2 * n^(2/3)` clamped default `segment_length` and zero-energy window check, paired with tuple-returning extractors `coherence`, `phase`, and `gain`.[^src-spectral][^manual-cross] `band_power` integrates two-sided spectral variance over `[f_low, f_high]` so `band_power(periodogram(y), 0, pi)` satisfies Parseval's identity `var(y; corrected=false)` for both even and odd sample lengths.[^src-spectral] Filter design tools `filter_bandpass` (FFT brick-wall band-pass preserving the DC mean when `f_low == 0` and forwarding `dates`, returning `BandpassFilterResult` from [Trend-Cycle Filters](filters.md)) and `transfer_function` (analytical gain and phase responses for `:hp` and `:baxter_king` with `2 <= pl < pu`, plus the random-walk benchmark `1 - e^{-i omega h}` for `:hamilton`) connect spectral theory directly to detrending workflows.[^src-spectral]

Frequency-domain white-noise hypothesis tests `test_fisher` (prescaling `yd` and evaluating `g` and `1 - k * g` in adaptive `BigFloat` precision `max(256, 2 * m + 64)` bits inside Fisher's exact alternating binomial sum to prevent cancellation) and `test_bartlett_white_noise` (prescaled Stephens-calibrated Kolmogorov-Smirnov cumulative periodogram test) subtype `StatsAPI.HypothesisTest`, complementing time-domain portmanteau tests in [Residual and Specification Diagnostics](../teststat/diagnostics.md).[^src-spectral][^manual-spectral] Caveats: `cross_spectrum` requires multiple segments (`n_segments > 1`, so `segment_length` must leave room for at least two overlapping windows) for meaningful coherence because a single unaveraged segment yields squared coherence identically equal to `1`, and `ccf(x, y)` defines lag `k` as `Cor(x_{t+k}, y_t)` (negative `k` means `x` leads `y`).[^src-spectral] `acf`, `pacf`, `acf_pacf`, `ccf`, `periodogram`, `spectral_density`, `cross_spectrum`, `coherence`, `filter_bandpass(d, f_low, f_high)`, `test_fisher`, and `test_bartlett_white_noise` accept [Typed Data Containers](../data/containers.md) (`TimeSeriesData`, and `PanelData` for `acf` / `spectral_density`), while `phase` and `gain` accept `AbstractVector` inputs only; all result types dispatch to `report` and `Tables.jl` (with `refs` covering `FisherTestResult` and `BartlettWhiteNoiseResult`), and `ACFResult`, `SpectralDensityResult`, `CrossSpectrumResult`, `TransferFunctionResult`, `BandpassFilterResult`, `BartlettWhiteNoiseResult` (`alpha=0.05`), and `FisherTestResult` (`alpha=0.05`) all dispatch to `plot_result`.[^src-spectral][^manual-spectral]

# Functions and types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [ACFResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/spectral/types.jl) | `ACFResult{T<:AbstractFloat} <: AbstractAnalysisResult` (`lags`, `acf`, `pacf`, `ci`, `ccf`, `q_stats`, `q_pvalues`, `nobs`) | Result container for ACF, PACF, combined ACF/PACF, and two-sided CCF with Ljung-Box statistics |
| [SpectralDensityResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/spectral/types.jl) | `SpectralDensityResult{T<:AbstractFloat} <: AbstractAnalysisResult` (`freq`, `density`, `ci_lower`, `ci_upper`, `method`, `bandwidth`, `nobs`) | Univariate spectral density estimate on `[0, pi]` with chi-squared confidence bands |
| [CrossSpectrumResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/spectral/types.jl) | `CrossSpectrumResult{T<:AbstractFloat} <: AbstractAnalysisResult` (`freq`, `co_spectrum`, `quad_spectrum`, `coherence`, `phase`, `gain`, `nobs`) | Welch bivariate cross-spectral density decomposition |
| [TransferFunctionResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/spectral/types.jl) | `TransferFunctionResult{T<:AbstractFloat} <: AbstractAnalysisResult` (`freq`, `gain`, `phase`, `filter`) | Analytical frequency response (`gain` and `phase`) of `:hp`, `:baxter_king`, or `:hamilton` filters |
| [FisherTestResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/spectral/diagnostics.jl) | `FisherTestResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` (`statistic`, `pvalue`, `peak_freq`, `nobs`) | Fisher (1929) hidden-periodicity `g`-test result |
| [BartlettWhiteNoiseResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/spectral/diagnostics.jl) | `BartlettWhiteNoiseResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` (`statistic`, `pvalue`, `nobs`) | Bartlett (1955) cumulative periodogram KS white-noise test result |
| [acf](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/spectral/acf.jl) | `acf(y; lags=0, conf_level=DEFAULT_CI_MACRO) -> ACFResult` (also `acf(d::Union{TimeSeriesData,PanelData}; var=nothing, ...)`) | Sample autocorrelation function and cumulative Ljung-Box `Q`-statistics |
| [pacf](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/spectral/acf.jl) | `pacf(y; lags=0, method=:levinson, conf_level=DEFAULT_CI_MACRO) -> ACFResult` | Sample partial autocorrelation function via `:levinson` or `:ols` |
| [acf_pacf](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/spectral/acf.jl) | `acf_pacf(y; lags=0, method=:levinson, conf_level=DEFAULT_CI_MACRO) -> ACFResult` | Single-pass joint ACF, PACF, and Ljung-Box computation |
| [ccf](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/spectral/acf.jl) | `ccf(x, y; lags=0, conf_level=DEFAULT_CI_MACRO) -> ACFResult` | Cross-correlation `Cor(x_{t+k}, y_t)` across `k in -lags:lags` |
| [periodogram](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/spectral/estimation.jl) | `periodogram(y; window=:rectangular, conf_level=DEFAULT_CI_MACRO) -> SpectralDensityResult` | Tapered FFT periodogram with energy normalization and `chi^2(2)` confidence bounds |
| [spectral_density](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/spectral/estimation.jl) | `spectral_density(y; method=:welch, kwargs...) -> SpectralDensityResult` | Multi-method consistent spectral estimator (`:welch`, `:smoothed`, `:ar`) |
| [band_power](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/spectral/diagnostics.jl) | `band_power(result::SpectralDensityResult, f_low::Real, f_high::Real) -> Real` | Two-sided integrated spectral variance over `[f_low, f_high] subseteq [0, pi]` |
| [cross_spectrum](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/spectral/cross.jl) | `cross_spectrum(x, y; window=:hann, segment_length=0, overlap=0.5) -> CrossSpectrumResult` | Welch cross-spectral density estimator between equal-length series `x` and `y` |
| [coherence](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/spectral/cross.jl) | `coherence(x, y; kwargs...) -> Tuple{Vector,Vector}` | Convenience extractor returning `(freq, coherence)` in `[0, 1]` |
| [phase](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/spectral/cross.jl) | `phase(x, y; kwargs...) -> Tuple{Vector,Vector}` | Convenience extractor returning `(freq, phase)` in radians |
| [gain](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/spectral/cross.jl) | `gain(x, y; kwargs...) -> Tuple{Vector,Vector}` | Convenience extractor returning `(freq, gain)` amplitude ratio |
| [filter_bandpass](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/spectral/filtering.jl) | `filter_bandpass(y, f_low, f_high; dates=nothing) -> BandpassFilterResult{T}` (also `filter_bandpass(y; f_low=2pi/32, f_high=2pi/6, dates=nothing)`) | Ideal frequency-domain brick-wall band-pass filter via FFT/IFFT (preserves DC mean when `f_low == 0`) |
| [transfer_function](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/spectral/filtering.jl) | `transfer_function(filter::Symbol; lambda=1600, K=12, pl=6, pu=32, h=8, n_freq=256) -> TransferFunctionResult` | Analytical cyclical frequency response for `:hp`, `:baxter_king`, or `:hamilton` |
| [test_fisher](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/spectral/diagnostics.jl) | `test_fisher(y::AbstractVector) -> FisherTestResult` | Fisher's exact maximum-periodogram `g`-test for hidden periodicities |
| [test_bartlett_white_noise](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/spectral/diagnostics.jl) | `test_bartlett_white_noise(y::AbstractVector) -> BartlettWhiteNoiseResult` | Bartlett's cumulative periodogram Kolmogorov-Smirnov test for white noise |

# Examples

```julia
using MacroEconometricModels

qd = load_example(:fred_qd)
sub = dropna(qd[:, ["GDPC1", "INDPRO"]])
gdp_g = 100.0 .* diff(log.(sub[:, "GDPC1"]))
ip_g  = 100.0 .* diff(log.(sub[:, "INDPRO"]))

r_acf   = acf_pacf(gdp_g; lags=16)
r_welch = spectral_density(gdp_g; method=:welch, window=:hann, overlap=0.5)
bc_var  = band_power(r_welch, 2pi / 32, 2pi / 6)   # 6-32 quarter business-cycle power
r_cs    = cross_spectrum(ip_g, gdp_g; window=:hann)
r_bp    = filter_bandpass(gdp_g, 2pi / 32, 2pi / 6)
tf_hp   = transfer_function(:hp; lambda=1600)

report(r_welch)
report(test_fisher(gdp_g))
```

# See also

* [Trend-Cycle Filters](filters.md) - defines `BandpassFilterResult` and the time-domain HP, Baxter-King, and Hamilton filters analyzed by `transfer_function`.
* [ARIMA, SARIMA, and ARFIMA Models](arima.md) - uses `acf_pacf` for Box-Jenkins lag identification and log-periodogram regressions (`test_gph`, `test_local_whittle`) for long-memory inference.
* [Residual and Specification Diagnostics](../teststat/diagnostics.md) - provides residual serial-correlation and normality diagnostics complementing `test_fisher` and `test_bartlett_white_noise`.
* [Static and Interactive Plotting](../infrastructure/plotting.md) - renders correlograms, spectral densities, coherence curves, and filter transfer functions via `plot_result`.

[^src-spectral]: MacroEconometricModels.jl src/timeseries/spectral source
[^manual-acf]: Autocorrelation Analysis manual
[^manual-spectral]: Spectral Density Estimation manual
[^manual-cross]: Cross-Spectral Analysis manual
[^api-timeseries]: Univariate Time Series API reference
