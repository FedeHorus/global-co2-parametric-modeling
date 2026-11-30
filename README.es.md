# Relación entre Consumo Energético per Cápita y Emisiones de CO₂ per Cápita (2023)

*[Read in English](README.md)*

Análisis estadístico y econométrico transversal sobre la relación entre el consumo de energía primaria per cápita (`kWh/persona`) y las emisiones de CO₂ per cápita (`t/persona`) en **203 países** a partir de datos de *Our World in Data*.

**Autores:** Federico Alejandro Acevedo Haedo, Fernando Daniel González, Maximiliano Harris, Daniel Alejandro Taberna, Valeria Belén Ovando

## Stack Tecnológico
* **Python:** `pandas`, `numpy`, `scipy`, `statsmodels`, `matplotlib`

## Resultados Principales y Diagnóstico de Modelos
* **Estimación y Distribución:** Media no ponderada de emisiones de $4,489\text{ t/persona}$ ($\text{IC } 95\%: [3,726; 5,252]$) frente a una mediana de $2,923\text{ t/persona}$, evidenciando asimetría positiva pronunciada.
* **Prueba de Hipótesis:** Contraste unilateral $t$ de Student frente al promedio mundial ponderado ($4,7078\text{ t/persona}$) con resultado $t = -0,565$ ($p = 0,714$).
* **Selección de Modelo (Lineal vs. Potencia):**
  * **Modelo Lineal (MCO):** $\hat{y} = 0,8640 + 0,00014706x$ ($r = 0,8703, R^2 = 0,757, \text{RMSE} = 2,710, \text{MAE} = 1,393$). El diagnóstico de residuos (Q-Q plot, residuos vs. ajustados, Durbin-Watson $= 2,043$) detectó heterocedasticidad y colas pesadas.
  * **Modelo Potencia Linealizado:** $y = 0,000514 \cdot x^{0,901}$ ($R^2_{\log} = 0,948$, $\text{RMSE original} = 2,674, \text{MAE original} = 1,195$), reflejando una elasticidad subproporcional ($b = 0,901$) y menor error predictivo en escala original.

## Contenido del Repositorio
* `report/Modelado_Parametrico_Energia_CO2.pdf` — Informe Técnico Completo y Anexos (Español).
* `report/Global_CO2_Parametric_Modeling_EN.pdf` — Informe Técnico Completo (Inglés).
* `README.md` — Documentación del proyecto en inglés.
