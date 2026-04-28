# Predicción del Módulo de Elasticidad del Concreto mediante Machine Learning

## Resumen

El módulo de elasticidad es una propiedad clave del concreto para el diseño estructural, pero las fórmulas empíricas tradicionales no capturan adecuadamente la influencia de la composición completa de la mezcla. Este estudio desarrolla y compara once modelos de machine learning —desde regresiones lineales hasta ensembles de árboles, redes neuronales y stacking— para predecir esta propiedad a partir de 15 variables de dosificación, utilizando 538 mezclas experimentales.

El flujo de trabajo se estructuró en seis etapas: análisis exploratorio con diagnóstico de multicolinealidad y correlaciones, ingeniería de características basada en principios físicos del concreto, optimización de hiperparámetros con validación cruzada sin data leakage, diseño de dos arquitecturas de redes neuronales con regularización completa, e implementación de stacking con predicciones out-of-fold para los meta-modelos.

El modelo Stacking Ridge alcanzó el mejor desempeño global con un MAE de 1622 MPa, RMSE de 2142 MPa y R² de 0.9139, superando ligeramente a XGBoost individual (MAE 1665 MPa, R² 0.9126). Las pruebas de Diebold-Mariano y Wilcoxon indicaron que esta diferencia no es estadísticamente significativa, por lo que ambos modelos se reportan como equivalentes en capacidad predictiva. El análisis de Friedman-Nemenyi confirmó que los métodos basados en árboles y el stacking constituyen un grupo de rendimiento superior frente a los modelos lineales y la red neuronal. Los intervalos de confianza al 95% estimados por bootstrap avalan la estabilidad de estos resultados.

**Palabras clave:** módulo de elasticidad, concreto, machine learning, stacking, XGBoost, predicciones out-of-fold, validación estadística.