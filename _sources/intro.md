# Predicción del Módulo de Elasticidad del Concreto mediante Machine Learning

## Contexto

El módulo de elasticidad del concreto es una propiedad mecánica fundamental que caracteriza su rigidez y capacidad de deformación bajo cargas de servicio. Su predicción precisa es esencial en el diseño estructural, ya que influye directamente en el cálculo de deflexiones, el control de fisuración y el análisis sísmico de edificaciones.

Las expresiones empíricas tradicionales, basadas únicamente en la resistencia a compresión, presentan limitaciones significativas al no considerar la influencia de la composición completa de la mezcla, incluyendo el tipo y proporción de agregados, aditivos y materiales cementantes suplementarios.

## Objetivo

Este proyecto desarrolla y compara múltiples modelos de machine learning para predecir el módulo de elasticidad del concreto a partir de 15 variables de composición. Se implementan desde modelos lineales (Ridge, SVR) hasta métodos basados en árboles (Random Forest, XGBoost), redes neuronales artificiales (ANN) y estrategias de ensemble (Stacking).

## Metodología

El flujo de trabajo comprende las siguientes etapas:

1. **Análisis Exploratorio de Datos (EDA)**: Caracterización estadística, detección de duplicados, análisis de normalidad del target y evaluación de multicolinealidad.

2. **Preprocesamiento**: Eliminación de variables redundantes, creación de indicadores técnicos (relación agua/cementante, porcentaje de reciclado) y partición estratificada entrenamiento/prueba (80/20) con escalado robusto.

3. **Modelado**: Optimización de hiperparámetros mediante validación cruzada (5-fold) sobre el conjunto de entrenamiento, asegurando que el conjunto de prueba permanece completamente oculto hasta la evaluación final.

4. **Ensemble**: Implementación de Stacking con Ridge como meta-modelo, utilizando predicciones Out-Of-Fold (OOF) para evitar data leakage.

## Resultados clave

El modelo Stacking alcanza el mejor rendimiento (R² = 0.903, MAE = 1736 MPa), superando marginalmente a XGBoost (R² = 0.901).

## Estructura del libro

- **01_EDA**: Análisis exploratorio y diagnóstico de datos
- **02_Preprocesamiento**: Limpieza, feature engineering y partición
- **03_Modelos_ML**: Entrenamiento y optimización de modelos clásicos
- **04_Redes_Neuronales**: Diseño y evaluación de ANN con arquitectura de ancho constante
- **05_Ensemble**: Stacking y red neuronal híbrida con predicciones OOF
- **06_Comparacion_Final**: Tablas y figuras consolidadas para publicación