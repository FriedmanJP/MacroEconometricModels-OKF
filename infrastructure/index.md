# Runtime Infrastructure

* [Core Type Hierarchy, Error Taxonomy, Serialization, and Reproducibility](core-runtime.md) - Package-wide abstract model and result hierarchies, StatsAPI conformance, typed MacroModelError exceptions, task-scoped logging, atomic JLD2 v2 model serialization, and SHA-256 ReproManifest provenance.
* [Kalman Filtering, Long-Run Variance, and Robust Covariance Kernels](numerical-kernels.md) - Discrete algebraic Riccati steady-state Kalman filtering alongside White heteroskedasticity-consistent, Newey-West HAC, Driscoll-Kraay spatial-panel, and Andrews/VARHAC long-run covariance kernels.
* [Publication Tables, Tidy Result Extraction, and Runtime Citations](reporting.md) - Task-scoped text, LaTeX, and HTML estimation reporting, domain-adaptive confidence conventions, unrounded coefficient and long-format Tables.jl extraction, RFC-4180 CSV export, and runtime AEA/BibTeX citations.
* [Interactive D3 and Static Vector/Raster Graphics Engine](plotting.md) - Unified plot_result visualization producing offline D3.js v7 HTML exhibits and pure-Julia Scene IR exports to publication-grade SVG, high-DPI PNG, and vector PDF.
