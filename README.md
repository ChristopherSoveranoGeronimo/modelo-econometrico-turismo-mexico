# Modelo Econométrico: Determinantes del Turismo en México (2012–2021)

Investigación cuantitativa y econométrica elaborada en la División Académica de Ciencias Económico Administrativas (DACEA - UJAT) para explicar los factores macroeconómicos e institucionales que determinan la actividad turística en México mediante análisis de series de tiempo (2012–2021).

## 🎯 Especificación del Modelo
Se formuló un modelo de **regresión lineal múltiple** bajo la siguiente relación funcional:

$$T = \beta_0 + \beta_1 P + \beta_2 PDS + \beta_3 I + \varepsilon$$

* **Variable dependiente ($T$):** Actividad Turística en México, medida mediante los Indicadores Trimestrales de la Actividad Turística (ITAT - INEGI).
* **Precio interno ($P$):** Índice de precios de los Bienes Característicos del Turismo (base 2018).
* **Precio de destino sustituto ($PDS$):** Gasto turístico emisor y costos relativos en el mercado competidor (Costa Rica).
* **Infraestructura ($I$):** Índice de volumen físico de la Inversión Fija Bruta en Construcción No Residencial (base 2018).

## 📊 Hallazgos Estadísticos y Metodológicos
* **Depuración y ajuste de especificación:** En la etapa inicial de 5 variables, el indicador de precios en transporte presentó un error de especificación ($R^2 = -0.1421$), mientras que ingreso y seguridad mostraron bajo poder explicativo individual. Al sustituir por el indicador de *Bienes Característicos del Turismo*, el ajuste se estabilizó ($R^2 = 0.6763$).
* **Alta capacidad explicativa:** Las tres variables independientes finales alcanzaron coeficientes de correlación individuales superiores a **0.82**:
  * **Precio de destino sustituto ($PDS$):** Correlación de **0.8710** ($R^2 = 0.7587$).
  * **Precio interno ($P$):** Correlación de **0.8224** ($R^2 = 0.6763$).
  * **Infraestructura ($I$):** Correlación de **0.8215** ($R^2 = 0.6748$).
* **Resiliencia ante choques exógenos:** El modelo evidencia que la demanda turística responde con mayor sensibilidad a la paridad cambiaria, la competitividad frente a destinos sustitutos y las políticas de apertura fronteriza (rebote tras la caída de 2020) que al ingreso interno.

## 📂 Contenido del Repositorio
* `modelo_econometrico_turismo_mexico.pdf`: Documento completo con marco teórico, operacionalización de variables, pruebas de correlación y regresiones simples y múltiples.
* `base_datos_turismo.xlsx`: Series de tiempo estandarizadas a periodicidad anual (2012–2021) con fuentes oficiales de INEGI, BCCR y SESNSP.
