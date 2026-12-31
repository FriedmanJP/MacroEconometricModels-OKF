---
type: Feature
title: "Interactive D3 and Static Vector/Raster Graphics Engine"
description: "Unified plot_result visualization producing offline D3.js v7 HTML exhibits and pure-Julia Scene IR exports to publication-grade SVG, high-DPI PNG, and vector PDF."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/plotting
tags: [infrastructure, plotting, visualization, d3js, svg, png, pdf]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:25:26Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:27:41Z" }
sources:
  - id: src-plotting
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/plotting
    title: "MacroEconometricModels.jl src/plotting directory"
  - id: src-panel-groups
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/panel.jl
    title: "MacroEconometricModels.jl src/data/panel.jl source"
  - id: manual-plotting
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/infrastructure/interactive_plotting.md
    title: "Unified Result Plotting manual page"
  - id: manual-export
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/infrastructure/publication_figure_export.md
    title: "Publication Figure Export manual page"
  - id: api-plotting
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/plotting.md
    title: "Graphics Engine API reference"
---

Statistical graphics across every fitted model, dynamic decomposition, hypothesis test, filter, input-output result, and [typed data container](../data/containers.md) enter through one generic function, `plot_result` (`348` first-argument types across `348` top-level `plot_result` method definitions in `src/plotting/`, `+39` new in `v2.2.2`, including `WoldRepresentation`, `IOData`, `GhoshModel`, `FootprintResult`, `NowcastDFM`/`NowcastBVAR`/`NowcastBridge`, `MGARCHForecast`, `GARCHMIDASForecast`, `MSForecast`, `StateSpaceForecast`, `DFGLSResult`, `LMUnitRootResult`, `EDFTestResult`, `CorTestResult`, `DumitrescuHurlinResult`, `FisherJohansenResult`, `PanelUnitRootSummary`, `NormalityTestSuite`, `ArellanoBondARTestResult`, `HallinLiskaResult`, `BaiNgQResult`, and `AmengualWatsonResult`).[^src-plotting][^manual-plotting] Dispatches accept `save_path::Union{AbstractString,Nothing}`, resolve `var`/`shock` selectors across `Integer` (rejecting `Bool`), `AbstractString`, `Symbol`, and `AbstractVector` on multi-series plots, standardize hypothesis-test significance parameters and docstrings to `alpha=0.05` (replacing `level=5`), reconstruct full quarter-end companion states across all active factor lags (`0:(p_eff - 1)`, covering all 5 Mariano-Murasawa `[1, 2, 3, 2, 1]/3` lags for quarterly targets) in `plot_result(::NowcastResult; view=:contributions)`, and support weighted posterior-draw `stat=:mean` (`r._weights`) plus `share_y=:row` on `BayesianImpulseResponse`.[^src-plotting] Each `plot_result` call executes a single data-extraction pass—resolving calendar forecast axes via `forecast_dates` and entity series labels via `groups` on `PanelData`—to populate a `PlotOutput` carrying both an interactive standalone HTML document (plus an IIFE-scoped embeddable `MIME"text/html"` fragment for Jupyter, Pluto, and Quarto) powered by a vendored offline copy of D3.js v7 with zero external CDN requests, and an immutable pure-Julia Scene IR (`spec`).[^src-plotting][^src-panel-groups][^manual-plotting] Visual profiles adapt automatically to econometric structure: macro dynamic exhibits (IRFs, FEVDs, forecasts) default to closed four-spine boxes with dual-channel confidence ribbons, whereas cross-sectional, event-study, and diagnostic exhibits (`view=:diagnostics`) use open L-spines with color-vision-deficiency-safe WCAG 2.1 AA palettes.[^manual-plotting]

Static publication export transforms the pure-Julia Scene IR directly into standalone SVG 1.1 XML (`render_svg`), high-resolution PNG byte streams (`render_png`), or vector PDF byte streams (`render_pdf`) without browser, Cairo, Pango, X11, or host font-config dependencies.[^manual-export][^api-plotting] Layout and text wrapping use precomputed DejaVu Sans Unicode advance-width tables for byte-identical cross-platform geometry, while `render_png` and `render_pdf` invoke bundled `resvg_jll` and `svg2pdf_jll` binaries pointed exclusively at vendored `.ttf` font assets (injecting an RFC 2083 `pHYs` physical-resolution chunk with IEEE 802.3 CRC-32 checksum into PNG outputs for exact `dpi` scaling in `[10, 2400]`).[^manual-export]

`save_plot` dispatches by file extension across `.html`/`.htm`, `.svg`, `.png`, and `.pdf` (and `display_plot` opens interactive figures in the system browser), accepting either a single `PlotOutput` or a vector/tuple batch of heterogeneous figures stacked vertically with deduplicated legends and isolated `<defs>` clip/gradient prefixes (`f1_`, `f2_`, ...).[^manual-plotting][^manual-export] Callers can override `theme` (`:default` light paper or `:dark`), `frame` (`:auto`, `:open`, `:box`), `ci_style` (`:auto`, `:band_dashed`, `:band`, `:dashed`, `:whisker`), and `width`/`height` at export time without recomputing or replotting the model; note that manually constructing a `PlotOutput(html)` without a Scene IR (`spec === nothing`) permits HTML export and notebook embedding but throws `ArgumentError` if passed to `render_svg`, `render_png`, or `render_pdf`.[^manual-export]

# Functions and types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [PlotOutput](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/plotting/engine/types.jl) | `struct PlotOutput` | Synchronized figure container holding offline D3.js `html::String`, notebook-embeddable `fragment::String`, and pure-Julia Scene IR `spec`. |
| [plot_result](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/plotting/data/missing_imputation.jl) | `plot_result(result; var=nothing, shock=nothing, vars=nothing, view=..., share_y=..., ncols=0, title="", save_path=nothing) -> PlotOutput` | Unified visualization entry point dispatching across `348` model, dynamic, test, filter, IO, diagnostic, and container types (`save_path` accepts any `AbstractString`; selectors accept `Integer`, `AbstractString`, `Symbol`, or `AbstractVector` on multi-series plots; hypothesis-test plots use `alpha=0.05`; `share_y` defaults vary by type, e.g., `:row` for IRFs and Bayesian IRFs). |
| [save_plot](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/plotting/engine/render_core.jl) | `save_plot(p_or_plots, path::AbstractString; [title="MacroEconometricModels Plots",] dpi=300, width=0, height=0, theme=:default, frame=:auto, ci_style=:auto, background=nothing) -> String` | Extension-dispatched exporter writing single or vertically stacked batch figures to `.html`, `.htm`, `.svg`, `.png`, or `.pdf` (`title` applies to vector/tuple batches only). |
| [display_plot](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/plotting/engine/render_core.jl) | `display_plot(p_or_plots[; title="MacroEconometricModels Plots"]) -> String` | Write an interactive D3 HTML page (single figure with no kwargs, or stacked multi-figure batch forwarding `save_plot` kwargs) to a temporary file and launch the system browser. |
| [render_svg](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/plotting/engine/svg_compose.jl) | `render_svg(p_or_plots; width=0, height=0, theme=:default, frame=:auto, ci_style=:auto) -> String` | Render a `PlotOutput` (or batch) from its pure-Julia Scene IR into a standalone UTF-8 SVG 1.1 XML string (`MIME"image/svg+xml"`). |
| [render_png](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/plotting/engine/raster.jl) | `render_png(p_or_plots; dpi=300, width=0, height=0, theme=:default, frame=:auto, ci_style=:auto, background=nothing) -> Vector{UInt8}` | Rasterize the pure-Julia SVG via vendored `resvg_jll` and DejaVu Sans fonts with an embedded RFC 2083 `pHYs` DPI chunk (`MIME"image/png"`). |
| [render_pdf](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/plotting/engine/raster.jl) | `render_pdf(p_or_plots; width=0, height=0, theme=:default, frame=:auto, ci_style=:auto) -> Vector{UInt8}` | Convert the pure-Julia SVG into a standalone vector PDF byte stream via bundled `svg2pdf_jll` (`MIME"application/pdf"`). |
| [forecast_dates](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/plotting/engine/helpers.jl) | `forecast_dates(fc::AbstractForecastResult) -> Union{Nothing,Vector{String}}` | Extract or extrapolate out-of-sample calendar date labels for forecast horizontal axes when source history carries dates. |
| [groups](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/panel.jl) | `groups(d::PanelData) -> Vector{String}` | Return ordered cross-sectional entity names (`d.group_names`) for panel indexing and entity-stable categorical series coloring. |

# Examples

```julia
using MacroEconometricModels

# Interactive D3 PlotOutput + light/dark SVG, 300-DPI PNG, and batch PDF export
mp = dropna(load_example(:mp_shocks)[:, ["ygap", "infl", "ffr"]])
var_m = estimate_var(mp, 2)
ir_res = irf(var_m, 10; ci_method=:bootstrap, n_boot=40, seed=2026)

p_irf = plot_result(ir_res; var="infl", shock="ffr")
p_io  = plot_result(leontief(load_example(:bea_io)))

svg_dark = render_svg(p_irf; theme=:dark, frame=:box)
mktempdir() do dir
    save_plot(p_irf, joinpath(dir, "infl_ffr.png"); dpi=300)
    save_plot((p_irf, p_io), joinpath(dir, "exhibits.pdf"); width=880)
end
```

# See also

* [Publication Tables, Tidy Result Extraction, and Runtime Citations](reporting.md) - companion `report`, `long_table`, and `refs` text/LaTeX/HTML output facade.
* [Core Type Hierarchy, Error Taxonomy, Serialization, and Reproducibility](core-runtime.md) - `AbstractAnalysisResult` and `AbstractForecastResult` hierarchies consumed by `plot_result` and `forecast_dates`.
* [Typed Data Containers and Tabular Interoperability](../data/containers.md) - `TimeSeriesData` and `PanelData` (`groups`) trajectory and correlation plots.
* [Data Diagnostics, Outlier Cleaning, and Missing-Data Imputation](../data/cleaning-imputation.md) - `MissingDiagnostic` and `ImputationResult` visual inspection dispatches on `plot_result`.

[^src-plotting]: MacroEconometricModels.jl src/plotting directory
[^src-panel-groups]: MacroEconometricModels.jl src/data/panel.jl source
[^manual-plotting]: Unified Result Plotting manual page
[^manual-export]: Publication Figure Export manual page
[^api-plotting]: Graphics Engine API reference
