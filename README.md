# Predicción de Fallas en Maquinaria mediante Machine Learning

## Descripción

Proyecto desarrollado para comparar modelos de Machine Learning aplicados al mantenimiento predictivo industrial utilizando el dataset AI4I 2020 Predictive Maintenance Dataset.

## Objetivo

Predecir fallas en maquinaria industrial y comparar el desempeño de:

- Logistic Regression
- Random Forest
- XGBoost

## Dataset

AI4I 2020 Predictive Maintenance Dataset

Variables predictoras:

- Type
- Air Temperature
- Process Temperature
- Rotational Speed
- Torque
- Tool Wear

Variable objetivo:

- Machine Failure
  - 0 = Sin falla
  - 1 = Falla

## Metodología

1. Análisis exploratorio de datos.
2. Identificación de Data Leakage.
3. Limpieza y preparación de datos.
4. División Train/Test (80/20).
5. Entrenamiento de modelos.
6. Evaluación mediante Accuracy, Precision, Recall y F1 Score.

## Resultados

| Modelo | Accuracy | Precision | Recall | F1 Score |
|----------|----------|----------|----------|----------|
| Logistic Regression | 96.85% | 66.67% | 14.71% | 24.10% |
| Random Forest | 98.40% | 87.50% | 61.76% | 72.41% |
| XGBoost | 98.70% | 90.38% | 69.12% | 78.33% |

## Conclusión

XGBoost presentó el mejor desempeño general al obtener el mayor Recall y F1 Score, convirtiéndose en la alternativa más adecuada para aplicaciones de mantenimiento predictivo donde es prioritario detectar la mayor cantidad posible de fallas reales.
## Actualización Rev 2

Mejoras implementadas:

- Dataset desbalanceado documentado.
- Optimización de hiperparámetros mediante Grid Search para Random Forest.
- Optimización de hiperparámetros mediante Grid Search para XGBoost.
- Evaluación mediante ROC-AUC.
- Comparación de desempeño entre modelos.
- Registro de experimentos utilizando MLflow.
- Propuesta de despliegue en producción para mantenimiento predictivo industrial.

### Resultados relevantes

**Random Forest**
- Optimizado mediante Grid Search.
- Evaluado con Accuracy, Precision, Recall, F1-Score y ROC-AUC.

**XGBoost**
- Mejores parámetros encontrados:
  - Learning Rate = 0.1
  - Max Depth = 6
  - N Estimators = 200
- F1 Score = 0.745
- ROC-AUC = 0.97

### Conclusión

XGBoost presentó el mejor desempeño general para la detección de fallas en maquinaria industrial, logrando una excelente capacidad de discriminación entre equipos con falla y equipos sin falla.
