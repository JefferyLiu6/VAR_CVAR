<div align="center">

# Quantitative Risk & Model Validation Framework

### Historical VaR/CVaR Backtesting and Fama-French Factor Stress Testing

`Python` &nbsp; `statsmodels` &nbsp; `Risk Analytics` &nbsp; `Model Validation` &nbsp; `Stress Testing`

</div>

## Executive Summary

This project builds a quantitative risk-validation workflow in two complementary case studies:

1. A rolling historical **Value at Risk (VaR)** and **Conditional Value at Risk (CVaR)** backtest on Citi (`C`) daily adjusted returns.
2. A **Fama-French three-factor** portfolio stress-testing model using OLS exposures, designed shocks, observed crisis periods, and Monte Carlo tail-risk estimation.

Results were verified against retrieved historical source data on **May 24, 2026**.

| Validation metric | Result |
| --- | ---: |
| Out-of-sample VaR/CVaR backtest observations | **1,004 daily observations** |
| Rolling estimation window | **252 trading days** |
| Confidence levels evaluated | **90%, 95%, 97.5%, 99%, 99.5%** |
| 99% VaR exceptions | **16 actual / 10.04 expected** |
| 99% Kupiec proportion-of-failures p-value | **0.0818** |
| Basel-style traffic-light assessment at 99% | **GREEN ZONE** |
| Fama-French stress scenarios evaluated | **10 scenarios / 4 historical crises** |
| Stress-model explanatory power | **R-squared = 0.7933** |
| Simulated 95% VaR / CVaR | **-9.81% / -13.22%** |

| Study | Universe | Frequency | Analysis period |
| --- | --- | --- | --- |
| VaR/CVaR backtest | Citi (`C`) | Daily adjusted returns | Jan 2020 - Dec 2024; 1,004 rolling forecasts after the initial window |
| Factor stress test | Equal-weight `NVDA`, `TSLA`, `JPM`, `PG` portfolio | Monthly adjusted returns | Feb 2020 - Feb 2024 |

## Model Validation Results

The historical backtest uses a one-year rolling window to estimate one-day tail losses from prior realized returns. Observed exception rates are compared against nominal exception rates at each confidence level.

<p align="center">
  <img src="assets/figures/validation_exception_rates.svg" width="100%" alt="Historical VaR exception-rate validation and key diagnostics">
</p>

| Confidence level | Expected exception rate | Observed exception rate | Exceptions | Kupiec p-value |
| ---: | ---: | ---: | ---: | ---: |
| 90.0% | 10.00% | 9.76% | 98 | 0.8000 |
| 95.0% | 5.00% | 4.78% | 48 | 0.7483 |
| 97.5% | 2.50% | 2.69% | 27 | 0.7043 |
| 99.0% | 1.00% | 1.59% | 16 | 0.0818 |
| 99.5% | 0.50% | 0.90% | 9 | 0.1093 |

At the 5% significance level, the Kupiec test does not reject the expected failure rate for any evaluated confidence level. At 99%, the model records more exceedances than expected but remains inside the notebook's Basel-style green threshold after scaling the traffic-light bands to the 1,004-observation evaluation sample.

## Factor Stress Testing

The stress-testing case study models monthly excess returns of an equal-weight portfolio of `NVDA`, `TSLA`, `JPM`, and `PG` using Fama-French market, size, and value factors:

```text
Portfolio Excess Return = alpha + beta_MKT * (MKT-RF) + beta_SMB * SMB + beta_HML * HML + error
```

| OLS estimate | Value | p-value |
| --- | ---: | ---: |
| Alpha | 0.0198 | 0.0035 |
| Market beta (`MKT-RF`) | 1.3665 | 0.0000 |
| Size beta (`SMB`) | 0.1452 | 0.4981 |
| Value beta (`HML`) | -0.4275 | 0.0017 |
| R-squared | 0.7933 | - |

The fitted factor exposures indicate strong market sensitivity and statistically significant negative value-factor exposure during the modeled period. Stress results include six designed shocks and four observed crisis-period factor realizations.

<p align="center">
  <img src="assets/figures/stress_scenario_returns.svg" width="100%" alt="Expected monthly returns under Fama-French stress scenarios">
</p>

| Scenario finding | Expected monthly return |
| --- | ---: |
| Most adverse designed shock: Market Crash | **-23.09%** |
| Most adverse historical observation: 2008 Financial Crisis (Oct) | **-20.63%** |
| 2020 COVID Crash (Mar) | -10.63% |
| 2000 Dot-Com Crash (Sep 2001) | -11.78% |
| 2022 Inflation Shock (Jun) | -6.21% |
| Most favorable designed shock: Economic Recovery | **15.09%** |

## Analytical Workflow

```mermaid
flowchart LR
    A["Adjusted market prices"] --> B["Daily returns: Citi (C)"]
    B --> C["Rolling historical VaR / CVaR"]
    C --> D["Exceptions, Kupiec test, Basel-style zone"]
    A --> E["Monthly portfolio returns"]
    F["Fama-French MKT-RF, SMB, HML factors"] --> G["OLS factor exposure model"]
    E --> G
    G --> H["Historical + hypothetical scenario shocks"]
    G --> I["Monte Carlo 95% VaR / CVaR"]
```

## Repository Contents

```text
VAR_CVAR/
|-- README.md
|-- requirements.txt
|-- 01_var_cvar_backtesting.ipynb
|-- 02_fama_french_stress_testing.ipynb
`-- assets/
    `-- figures/
        |-- validation_exception_rates.svg
        `-- stress_scenario_returns.svg
```

| Notebook | Purpose |
| --- | --- |
| [`01_var_cvar_backtesting.ipynb`](01_var_cvar_backtesting.ipynb) | Rolling historical VaR/CVaR estimation, exception-rate reporting, Kupiec and binomial tests, and a sample-scaled traffic-light assessment. |
| [`02_fama_french_stress_testing.ipynb`](02_fama_french_stress_testing.ipynb) | Portfolio return construction, direct Kenneth French factor ingestion, OLS estimation, scenario stress testing, contribution analysis, and simulated VaR/CVaR. |

## Data and Technology

| Component | Selection |
| --- | --- |
| Market price data | Yahoo Finance via `yfinance`, adjusted close basis |
| Factor data | Kenneth R. French Data Library, monthly Fama-French three-factor file |
| Analysis libraries | `pandas`, `numpy`, `scipy`, `statsmodels` |
| Visualization | `matplotlib`, `seaborn` |
| Validation methods | Historical simulation, Kupiec POF test, binomial test, traffic-light diagnostic |

## Reproduce the Analysis

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

Run the notebooks in numeric order. Both workflows retrieve external source data during execution; published values above reflect the verified project configuration and may change if upstream data providers revise historical series.

## Scope and Interpretation

- VaR and CVaR are empirical/model-based risk estimates, not loss guarantees.
- The traffic-light result is a Basel-style diagnostic with thresholds scaled to this longer evaluation sample, rather than a regulatory submission.
- Stress scenarios estimate sensitivity to factor shocks and should be interpreted as structured model outcomes, not return forecasts.
