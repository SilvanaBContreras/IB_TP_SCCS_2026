# Cuando el fraude cambia de forma: qué modelo desplegar cuando los datos ya no son los de antes

Una campaña masiva de phishing por SMS cambió la distribución de las operaciones de un banco y puso en duda a los cinco modelos de detección de fraude en uso. El modelo con mejor desempeño reportado resultó ser el peor después del cambio. Este repositorio reanaliza los cinco con inferencia bayesiana y recomienda cuál desplegar, teniendo en cuenta la incertidumbre de cada estimación en lugar de comparar un único número.

Presentación: https://t.ly/xHrXy

Los datos son simulados: alrededor de 1,2 millones de operaciones en 24 meses, con etiquetado completo al inicio y del 30% después.

**Autores:** Lucas Chicco, Silvana Contreras, Ramiro Santamaría y Sofía Scaiano

## Hallazgos principales

- La variable `terminal_risk_score` deja de ser explicativa después de la campaña.
- Por eso el modelo con mejor F1 reportado (0,842) cae a una mediana de 0,104 en la ventana operativa.
- Recomendamos un modelo de boosting moderado: mediana de F1 de 0,321 (intervalo de credibilidad del 95%: 0,293 a 0,349), con probabilidad de superar al anterior del 100% y al siguiente mejor del 68,5%.

## Método

- Posteriors Beta-Binomial de precisión y sensibilidad, propagados por Monte Carlo al F1, con intervalos HPDI del 95%.
- Trayectoria mensual del F1 de cada modelo y análisis de drift por ventana temporal.
- Matriz de dominancia bayesiana entre modelos.
- Clustering de tipos de fraude.

## Estructura

| Archivo | Contenido |
|---|---|
| `IB_TP_SCCS_2026_EDA.Rmd` | Análisis exploratorio por ventana temporal y drift |
| `IB_TP_SCCS_2026_base.Rmd` | Reanálisis bayesiano: posteriors, F1, trayectorias y dominancia |
| `modelos.ipynb` | Evaluación y reentrenamiento de los modelos, análisis de umbral |
| `clustering_fraudes.ipynb` | Clustering de tipos de fraude |
| `clasificador_tipo_fraude.ipynb` | Clasificador de tipo de fraude |
| `graficos/` | Figuras |

## Contexto

Desarrollado en el marco de Inferencia Bayesiana, a cargo de Franco Marsico, Maestría en Ciencia de Datos e IA, Facultad de Ciencias Exactas y Naturales, Universidad de Buenos Aires (2026).
