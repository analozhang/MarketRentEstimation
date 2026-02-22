# Market Rent Estimation

### Hedonic Price Model & Rolling-Window Enhancement

---

## 1. Overview

This project evaluates and improves a hedonic rent index used to estimate market rents in commercial real estate (CRE). The focus is on increasing responsiveness to structural market shifts while preserving interpretability.

---

## 2. Baseline Methodology

The current approach follows a semi-log hedonic time-dummy specification:

$$
\log(R_{i,t}) = \alpha + \mathbf{X}_{i,t}\boldsymbol{\beta} + \gamma_t + \varepsilon_{i,t}
$$

where:

* $R_{i,t}$ is the starting rent for lease $i$ executed in quarter $t$,
* $\mathbf{X}_{i,t}$ is a vector of hedonic controls (e.g., `LEASE_TYPE`, `BUILDING_FLOORS`, `YEAR_BUILT`, `BUILDING_CLASS`, `SUBLEASE`, `ADDRESS_SUBMARKET_ID`),
* $\gamma_t$ is the time-dummy coefficient capturing the market rent level in quarter $t$,
* $\varepsilon_{i,t}$ is an idiosyncratic error term.

The model is estimated using **pooled OLS** across all available quarters. The estimated time-dummy coefficients $\gamma_t$ are then transformed into a market rent index by selecting a base quarter ($t_0=2008Q3$) and rebasing the index to 100:

$$
\text{Index}_t = 100 \times \exp(\gamma_t - \gamma_{t_0})
$$

### Strengths

* Clear interpretability of coefficients
* Mix-adjusted rent index via time dummies
* Straightforward economic interpretation

### Structural Limitation

The pooled specification assumes stable relationships between rent and covariates across decades. This can reduce responsiveness when pricing dynamics shift materially (e.g., post-COVID structural changes in office demand).

---

## 3. Proposed Extension: Rolling-Window Estimation

To relax the assumption of parameter stability, the baseline methodology is extended by estimating the hedonic model using a rolling time window of fixed length (W=8) quarters.
At each quarter (t), the model is re-estimated using only transactions observed in the window:

$$
{[t - W + 1, \ldots, t]}
$$

Within each rolling window, the same hedonic specification is estimated:

$$
\log(R_{i,\tau}) = \alpha^{(t)} + \mathbf{X}_{i,\tau}\boldsymbol{\beta}^{(t)} + \gamma^{(t)}_\tau + \varepsilon_{i,\tau},
\quad \tau \in [t - W + 1, t]
$$

The rolling index is then constructed using quarter-to-quarter growth rates implied by adjacent time-dummy coefficients from the same window:

$$
g_t = \exp\big(\gamma^{(t)}_t - \gamma^{(t)}_{t-1}\big)
$$

Starting from the base quarter ($t_0=2008Q3$) with index value 100, the index is chained forward:

$$
\text{Index}_t = \text{Index}_{t-1} \times g_t
$$

and backward analogously for periods prior to the base quarter:

$$
\text{Index}_t = \frac{\text{Index}_{t+1}}{\exp\big(\gamma^{(t+1)}_{t+1} - \gamma^{(t+1)}_{t}\big)}
$$

This allows coefficients to evolve over time while preserving index construction through quarter effects estimated within each window.

### Expected Benefits

* Greater alignment with current market conditions
* Reduced reliance on outdated pricing regimes
* Improved responsiveness to inflection points

### Trade-off

* Higher variance due to smaller estimation samples
* Potential sensitivity during low-volume periods

---

## 4. Validation Framework

A rolling out-of-sample backtest was implemented over the final 8 quarters:

For each test quarter:

* **Baseline model** trained on all historical data up to that date
* **Rolling model** trained on the most recent 8 quarters

Performance evaluated using: **MAPE**, **MAE**, **RMSE**.

Important note: Because time dummies are included, unseen test quarters are encoded as the reference category. Therefore, validation primarily assesses structural explanatory power rather than directly validating unseen quarter fixed effects.

---

## 5. Conclusion and Other Approaches

The results show that both approaches capture the same underlying market dynamics and major economic regimes, but the rolling-window model places greater emphasis on recent transactions, allowing it to adjust more quickly to changing market conditions and improving its relevance for estimating current market rents.

### Other Potential Extensions

* **Feature Enrichment:** Expand the hedonic specification with economically meaningful variables, such as interaction terms (e.g., `RENOVATION_INFO×RENOVATION_AGE`) and continuous measures like `PROPERTY_SIZE`, to better capture quality and scale effects in rent determination.

* **Regularization (Ridge Regression):** As feature complexity increases, ridge regression can improve coefficient stability by shrinking correlated predictors, reducing overfitting while retaining all explanatory variables.

---

## 6. Repository Contents

```
analysis.ipynb    → Technical implementation  
critique.pdf      → Written methodology assessment
dataset.csv       → Office lease transaction sample
requirements.txt  → Python dependencies
```
