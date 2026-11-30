# Per Capita Energy Consumption & CO₂ Emissions: Parametric Modeling (2023)

*[Leer en Español](README.es.md)*

Cross-sectional econometric and statistical analysis investigating the relationship between primary energy consumption per capita (`kWh/person`) and CO₂ emissions per capita (`t/person`) across **203 countries** using *Our World in Data*.

**Authors:** Federico Alejandro Acevedo Haedo, Fernando Daniel González, Maximiliano Harris, Daniel Alejandro Taberna, Valeria Belén Ovando

## Tech Stack
* **Python:** `pandas`, `numpy`, `scipy`, `statsmodels`, `matplotlib`

## Key Results & Model Diagnostics
* **Distribution & Interval Estimation:** Unweighted country mean emissions of $4.489\text{ t/person}$ ($95\%\text{ CI}: [3.726, 5.252]$) vs. median $2.923\text{ t/person}$, highlighting strong positive skewness driven by fossil-fuel-intensive economies.
* **Benchmark Hypothesis Testing:** One-sided Student's $t$-test against the population-weighted global average ($4.7078\text{ t/person}$) yielded $t = -0.565, p = 0.714$.
* **Model Selection (Linear vs. Power):**
  * **OLS Linear Model:** $\hat{y} = 0.8640 + 0.00014706x$ ($r = 0.8703, R^2 = 0.757, \text{RMSE} = 2.710, \text{MAE} = 1.393$). Diagnostic plots (Q-Q, residuals vs. fitted, Durbin-Watson $= 2.043$) revealed heteroscedasticity and heavy-tailed errors.
  * **Linearized Power Model:** $y = 0.000514 \cdot x^{0.901}$ ($R^2_{\log} = 0.948$, original-scale $\text{RMSE} = 2.674, \text{MAE} = 1.195$), capturing a sub-proportional elasticity ($b = 0.901$) and lowering out-of-scale prediction error.

## Repository Contents
* `report/Global_CO2_Parametric_Modeling_EN.pdf` — Full Technical Report (English).
* `report/Modelado_Parametrico_Energia_CO2.pdf` — Full Technical Report & Appendices (Spanish).
* `README.es.md` — Project documentation in Spanish.
