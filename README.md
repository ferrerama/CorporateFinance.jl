# CorporateFinance.jl

[![docs dev](https://img.shields.io/badge/docs-dev-blue.svg)](https://ferrerama.github.io/CorporateFinance.jl/dev/)
[![CI](https://github.com/ferrerama/CorporateFinance.jl/actions/workflows/CI.yml/badge.svg)](https://github.com/ferrerama/CorporateFinance.jl/actions/workflows/CI.yml)
[![codecov](https://codecov.io/gh/ferrerama/CorporateFinance.jl/branch/main/graph/badge.svg)](https://codecov.io/gh/ferrerama/CorporateFinance.jl)
[![Aqua QA](https://raw.githubusercontent.com/JuliaTesting/Aqua.jl/master/badge.svg)](https://github.com/JuliaTesting/Aqua.jl)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Julia](https://img.shields.io/badge/Julia-1.10%2B-9558B2?logo=julia)](https://julialang.org)

A Julia package for corporate valuation: from the cost of capital to the equity value of a company.

## Scope of CorporateFinance.jl

`CorporateFinance.jl` covers the main steps of a corporate valuation:

| Step | Functions |
|---|---|
| Cost of capital | `capm`, `wacc`, `beta_regression`, `unlever_beta`, `relever_beta` |
| Valuation | `perpetuity`, `terminal_value`, `fade_forecast`, `dcf_valuation`, `dcf_sensitivity`, `equity_value` |

## Not covered by this package

Present value, NPV and IRR are provided by [FinanceCore.jl](https://github.com/JuliaActuary/FinanceCore.jl) (`pv`, `irr`).

Payback is provided by [ActuaryUtilities.jl](https://github.com/JuliaActuary/ActuaryUtilities.jl) (`breakeven`).

This package does not attempt to model market microstructure, portfolio optimization, or derivatives pricing — for that, see packages like [FinanceModels.jl](https://github.com/JuliaActuary/FinanceModels.jl) or [InterestRates.jl](https://github.com/felipenoris/InterestRates.jl).

## Installation

CorporateFinance.jl is installed from GitHub. To use the latest release:

```julia
using Pkg
Pkg.add(url = "https://github.com/ferrerama/CorporateFinance.jl", rev = "v0.1.0")
```

Without `rev`, it follows the development version on `main`.
Releases and their changes are listed in [CHANGELOG.md](CHANGELOG.md).
Registration in the General registry is planned for a later release.

## Quick example

```julia
using CorporateFinance

# --- Beta: unlever a comparable company, relever to the target structure ---
bu = unlever_beta(beta = 1.3, tax = 0.30, E = 500_000, D = 500_000)
bl = relever_beta(beta = bu, tax = 0.30, E = 800_000, D = 200_000)

# --- Cost of equity (CAPM), including a country risk premium ---
ke = capm(rf = 0.04, beta = bl, erp = 0.055, crp = 0.02)

# --- Weighted Average Cost of Capital ---
w = wacc(ke = ke, kd = 0.06, tax = 0.30, E = 800_000, D = 200_000)

# --- DCF: forecast free cash flows + terminal value (2% growth) ---
fcf = [120_000, 135_000, 150_000, 160_000, 170_000]
r = dcf_valuation(fcf; wacc = w, g = 0.02)
r.enterprise_value

# --- Sensitivity table: rows follow waccs, columns follow gs ---
dcf_sensitivity(fcf; waccs = [0.09, 0.10, 0.11], gs = [0.015, 0.02, 0.025])

# --- Equity value ---
equity = equity_value(ev = r.enterprise_value, debt = 200_000, cash = 30_000)
```

## Application: a valuation report in LaTeX

An application of CorporateFinance.jl combined with LaTeX through [juliatex](https://github.com/ferrerama/juliaTex): the valuation above written as a [LaTeX report](https://github.com/ferrerama/juliaTex/tree/main/example) whose code runs when the document is compiled.
It covers the cost of capital, the DCF, a valuation bridge and a sensitivity table; see the resulting [PDF](https://github.com/ferrerama/juliaTex/blob/main/example/analysis.pdf) or its [Markdown version](https://github.com/ferrerama/juliaTex/blob/main/example/analysis.md).

## Application: a live valuation in Excel

CorporateFinance.jl can also work behind an Excel sheet through [LiveExcel.jl](https://github.com/ferrerama/LiveExcel.jl).
The [valuation example](https://github.com/ferrerama/LiveExcel.jl/blob/main/examples/valuation.jl) keeps the assumptions in Excel and calls `capm`, `wacc`, `dcf_valuation`, `equity_value` and `dcf_sensitivity` every time one of them changes.
It needs Windows and Excel; CorporateFinance.jl itself runs on any system.

## Running the tests

```julia
using Pkg
Pkg.activate(".")
Pkg.test()
```

## Contributing

Issues and pull requests are welcome — for example, a bug fix or an improvement to input validation. Please include a test for any new function in `test/runtests.jl`.

## License

CorporateFinance.jl is licensed under the [MIT License](LICENSE).
