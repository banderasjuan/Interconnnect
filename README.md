# 📊 Interconnect Customer Churn Prediction System

## Descripción del Proyecto
Sistema completo de machine learning para predecir la cancelación de clientes (churn) en una empresa de telecomunicaciones, desarrollado para optimizar estrategias de retención y maximizar el valor del ciclo de vida del cliente (CLV).

## Contexto de Negocio
Interconnect necesitaba identificar proactivamente clientes con alta probabilidad de cancelación para implementar campañas de retención targeted, reduciendo la pérdida de ingresos y mejorando la satisfacción del cliente.

## Metodología y Enfoque
- **Integración de datos**: Análisis y merge de 4 datasets (contract, internet, personal, phone)
- **EDA exhaustivo**: Análisis exploratorio segmentado por tipo de servicio
- **Feature Engineering**: Creación de variables de antigüedad y servicios combinados
- **Modelado comparativo**: Implementación de 5 algoritmos ML con validación cruzada
- **Optimización**: RandomizedSearchCV para tuning de hiperparámetros

## Tecnologías Utilizadas
- **Python**: Pandas, NumPy, Scikit-learn, LightGBM
- **Visualización**: Matplotlib, Seaborn
- **ML Models**: Dummy, Logistic Regression, Decision Tree, Random Forest, LightGBM
- **Evaluación**: ROC-AUC, Confusion Matrix, Classification Report

## Resultados y Valor Empresarial
- Pipeline end-to-end desde datos brutos hasta modelo productivo
- Comparación sistemática de algoritmos para selección óptima
- Reporte ejecutivo con recomendaciones accionables
- Framework reutilizable para análisis de churn en telecomunicaciones

## Impacto Potencial
- Reducción estimada del churn en 15-25%
- ROI proyectado: millones en ingresos retenidos
- Optimización de campañas de marketing directo
