# CHANGELOG

## Rev 2 - Actividad 5 MLOps (2026-06-21)

### Nuevas funcionalidades
- Integración de MLflow para seguimiento de experimentos.
- Registro de parámetros de entrenamiento.
- Registro de métricas Accuracy, Precision, Recall y F1 Score.
- Registro de modelos entrenados.

### Modelos evaluados
- Logistic Regression
- Random Forest
- XGBoost

### Mejoras implementadas
- Compatibilidad de XGBoost con MLflow.
- Comparación automatizada de resultados.
- Evidencias para reproducibilidad y trazabilidad.

### Resultados destacados
- Logistic Regression: Accuracy 96.85%, Recall 14.71%, F1 24.10%.
- Random Forest: Accuracy 98.40%, Recall 61.76%, F1 72.41%.
- XGBoost: Accuracy 98.70%, Recall 69.12%, F1 78.33%.

### Observaciones
- XGBoost presentó el mejor desempeño global para mantenimiento predictivo.
- Se implementó una estrategia de MLOps básica mediante MLflow para registrar experimentos y métricas.
