# Motor Insurance Claims Prediction

> EDA and predictive modelling pipeline estimating ultimate motor insurance claim settlement costs at first notification of loss (FNOL) — using claim, policyholder, and third-party data.

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)

---

## Problem

Accurate early estimates of claim settlement costs help insurers reserve capital correctly and prioritise claims-handling resources. The goal is to predict `Ultimate_Claim_Amount` as early as possible in the claim lifecycle, using only information available at FNOL.

---

## Approach

1. **Data Loading**: Three linked tables — claims, policyholders, and third parties
2. **EDA**: Distribution analysis of `Ultimate_Claim_Amount` on linear and log scales; outlier identification; cross-table profiling
3. **Feature Engineering**: Table joins, date features, claim type and complexity flags, policyholder demographics
4. **Modelling**: Regression model to predict ultimate settlement cost from FNOL-available features

---

## Dataset

| File | Description |
|------|-------------|
| `data/claims.csv` | One row per claim — dates, type, complexity, initial estimate, settled amount |
| `data/policyholders.csv` | Policyholder demographics and policy details |
| `data/third_parties.csv` | Third-party involvement and liability information |

---

## How to Run

**Install dependencies:**
```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

**Open the notebook:**
```bash
jupyter notebook Untitled.ipynb
```

---

## Tech Stack

`Python` · `pandas` · `NumPy` · `matplotlib` · `scikit-learn`

---

## Project Structure

```
motor-insurance/
├── Untitled.ipynb          # Main analysis and modelling notebook
├── data/
│   ├── claims.csv
│   ├── policyholders.csv
│   └── third_parties.csv
└── visualizations/
    ├── ultimate_claim_hist_linear.png
    └── ultimate_claim_hist_log.png
```
