# Estadística Computacional — Grupo 10

## Sumativa 3: Modelamiento Predictivo Integrado — WeatherAUS

**Autor:** Marco Basso Barrientos  
**Asignatura:** MCDI501 – Estadística Computacional  
**Programa:** Magíster en Ciencia de Datos e Inteligencia Artificial  
**Institución:** Universidad Andrés Bello (UNAB)  
**Docente:** Dr. Jean Paul Maidana Gonzalez  
**Año:** 2026

## 1. Descripción del proyecto

El proyecto desarrolla un modelo de regresión logística para estimar la ocurrencia de precipitaciones al día siguiente (`RainTomorrow`), integrando los resultados exploratorios de la Sumativa 1 y los procedimientos inferenciales, de remuestreo y simulación de la Sumativa 2.

## 2. Datos

Se utiliza [WeatherAUS — Rain in Australia](https://www.kaggle.com/datasets/jsphyg/weather-dataset-rattle-package), con registros diarios de 49 localidades australianas entre noviembre de 2007 y junio de 2017.

| Indicador | Resultado |
|---|---:|
| Observaciones originales | 145.460 |
| Variables originales | 23 |
| Observaciones válidas | 142.193 |
| Registros válidos con faltantes | 85.773 (60,32 %) |
| Prevalencia de lluvia | 22,42 % |
| Entrenamiento | 99.452 |
| Prueba | 42.694 |
| Registros excluidos por separación temporal | 47 |

## 3. Metodología

- Partición cronológica aproximada 70/30, con separación de un día entre entrenamiento y prueba.
- Diagnóstico de faltantes mediante Chi-cuadrado y V de Cramér; MAR como supuesto de trabajo.
- Ajuste de 16 regresiones lineales múltiples para imputación numérica y modas para variables categóricas.
- Comparación de eliminación de casos completos, imputación simple e imputación por regresión.
- Estandarización, codificación One-Hot y componentes estacionales seno y coseno.
- Construcción de tres modelos logísticos: M1 (S1/S2), M2 (Stepwise) y M3 (BIC).
- Selección del modelo mediante BIC antes de evaluar el conjunto de prueba.
- Bootstrap de 500 réplicas con bloques temporales de 30 días.
- Diagnóstico de multicolinealidad, linealidad en el logit, residuos e influencia.

## 4. Resultados

Los 16 modelos de imputación redujeron el RMSE respecto de la mediana. La imputación por regresión conservó todos los registros de entrenamiento y prueba y redujo aproximadamente un 45 % la alteración media de las correlaciones de Spearman respecto de la imputación simple.

### Desempeño en prueba (umbral 0,5)

| Modelo | Predictores | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|---:|
| M1 – S1/S2 | 7 | 0,8328 | 0,6911 | 0,4404 | 0,5380 | 0,8352 |
| M2 – Stepwise | 15 | 0,8426 | 0,7122 | 0,4828 | 0,5755 | 0,8596 |
| **M3 – BIC** | **14** | **0,8430** | **0,7134** | **0,4840** | **0,5768** | **0,8598** |

M3 obtuvo el menor BIC (70.751,70). Su especificidad en prueba fue 94,48 %. Los 500 remuestreos convergieron y todos los intervalos Bootstrap del 95 % de los odds ratios excluyeron el valor 1.

### Predictores destacados

| Predictor | Odds ratio |
|---|---:|
| Humidity3pm | 2,9176 |
| WindGustSpeed | 2,1408 |
| RainToday_Yes | 1,8926 |
| Sunshine | 0,7063 |

Los odds ratios describen asociaciones condicionales, no efectos causales.

## 5. Reproducción del análisis

Entorno: Python 3 y Jupyter Notebook o Google Colab. Dependencias principales (sin versiones fijadas):

```bash
pip install numpy pandas scipy scikit-learn statsmodels matplotlib seaborn
```

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/Marco-Basso-B/Estadistica-Computacional-Grupo-10.git
   cd Estadistica-Computacional-Grupo-10
   ```

2. Obtener el dataset WeatherAUS desde el enlace de Kaggle indicado anteriormente.
3. Abrir el notebook de la Sumativa 3 y configurar la ruta del dataset según la celda de carga.
4. Ejecutar las celdas secuencialmente, desde la carga de datos hasta la consolidación de resultados.

## 6. Entregables de la Sumativa 3

- Notebook ejecutado (`.ipynb`) con metodología, código y resultados.
- Informe académico: `Sumativa-3_Grupo-10_Marco-Basso.docx` (documento fuente; entrega final en PDF según pauta).
- Resultados consolidados del análisis.
- Presentación y video de exposición.

Los nombres y rutas definitivos del notebook y de los demás entregables dependen de su organización en el repositorio.

## 7. Limitaciones

- El mecanismo MAR no está demostrado; no se descarta MNAR.
- Heterocedasticidad y residuos no normales en las regresiones de imputación.
- Incertidumbre adicional por imputación determinista y auxiliar.
- Multicolinealidad elevada entre Pressure9am y Pressure3pm y relaciones no lineales en el logit.
- Bootstrap condicionado a la imputación y selección de variables.
- Ausencia de validación cruzada temporal adicional y validación externa independiente.
- Sensibilidad inferior al 50 % con el umbral evaluado.

## 8. Conclusión

La imputación mediante regresión y la selección por BIC ofrecen un equilibrio favorable entre cobertura, conservación de asociaciones y desempeño predictivo. El modelo tiene potencial para apoyar la planificación agrícola y la gestión hídrica, aunque sus limitaciones impiden considerarlo un sistema autónomo de alerta sin evaluación adicional.

## 9. Referencias

- Basso Barrientos, M. (2026). Evaluaciones Sumativas 1 y 2. MCDI501, Estadística Computacional.
- Efron, B., & Tibshirani, R. J. (1993). *An Introduction to the Bootstrap*. Chapman & Hall.
- Hosmer, D. W., Lemeshow, S., & Sturdivant, R. X. (2013). *Applied Logistic Regression* (3.ª ed.). Wiley.
- Little, R. J. A., & Rubin, D. B. (2019). *Statistical Analysis with Missing Data* (3.ª ed.). Wiley.
- James, G., Witten, D., Hastie, T., & Tibshirani, R. (2021). *An Introduction to Statistical Learning* (2.ª ed.). Springer.
- Kaggle. [Rain in Australia (WeatherAUS)](https://www.kaggle.com/datasets/jsphyg/weather-dataset-rattle-package).

---
Proyecto académico — Universidad Andrés Bello.
