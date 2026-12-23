# Digital Option Pricing in the SABR Model

Analytical approximation and numerical validation for pricing **European digital (binary) call options** within the **SABR stochastic volatility model**.

## Overview

Building on the work of Hagan et al. ([1], [3]), this thesis presents a rigorous derivation of a closed-form approximation for European digital call option prices in the SABR model. Using **asymptotic perturbation methods** applied to the model's Kolmogorov forward and backward equations, the derivation yields an effective forward equation whose solution produces the digital option pricing formula.

To evaluate accuracy, the closed-form formula is benchmarked numerically against:
* **Monte Carlo simulation**
* **An alternative approximation** derived from the vanilla SABR formula

### Key Findings
The numerical analysis confirms **high precision for short-dated options**, while identifying parameter regimes—particularly for **long maturities**—where the approximation error becomes significant.

---

## Repository Contents

* **`DigitalOptionPricingInTheSabrModel.pdf`** — Full thesis containing the theoretical derivation, proofs, and numerical error analysis.
* **`SABR-Model-Binary-Pricing.ipynb`** — Jupyter notebook implementing the pricing formulas, Monte Carlo benchmarks, and numerical experiments.
* **`sabr_all_run_plots.pdf`** — Compiled visual outputs, including price curve comparisons and pricing error heatmaps.

---

## Thesis Structure

1. **Introduction**
2. **Model Setup**
3. **Normal Model**
4. **Pricing Digital Call in SABR Model** — Model definition and main pricing formula (Theorem 4.2.1)
5. **Proof of Theorem 4.2.1** — Effective forward equation, transformations, solving for the digital option price, and transforming to the normal model
6. **Numerical Results Analysis** — Methodology, models under comparison, performance metrics, price curve comparisons, pricing error heatmaps, and conclusions
7. **Appendix A** — Kolmogorov equations for the SABR model
8. **Bibliography**

---

## Usage

Open `SABR-Model-Binary-Pricing.ipynb` in **Jupyter Notebook**, **JupyterLab**, or **VS Code** to explore the code and reproduce the numerical comparisons and plots.
