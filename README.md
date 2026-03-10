# Analisis-evasion-de-clientes-parte2
En es cedigo se muestra el analisis de evasion de clientes usando mchine learning.
# 📡 TelecomX – Predicción de Cancelación de Clientes (Churn)

**Objetivo:** Construir y evaluar modelos de Machine Learning para predecir qué clientes tienen mayor probabilidad de cancelar el servicio.

---
| Paso | Descripción |
|------|-------------|
| 1 | Carga y limpieza de datos |
| 2 | Codificación de variables categóricas |
| 3 | Análisis de desbalance de clases |
| 4 | Balanceo con Oversampling |
| 5 | Normalización |
| 6 | Matriz de correlación |
| 7 | Análisis de variables vs cancelación |
| 8 | División entrenamiento/prueba |
| 9 | Entrenamiento de modelos |
| 10 | Evaluación y comparación |
| 11 | Importancia de variables |


##  Normalización / Estandarización

| Modelo | Requiere normalización | Razón |
|--------|----------------------|-------|
| Regresión Logística | ✅ Sí | Optimización por gradiente sensible a escala |
| KNN | ✅ Sí | Basado en distancias euclidianas |
| Random Forest | ❌ No | Basado en particiones binarias de árboles |
| Decision Tree | ❌ No | Invariante a transformaciones monotónicas |

Se aplica **`StandardScaler`** (media=0, std=1) solo para los modelos que lo requieren.


### 🔍 Análisis Crítico de Modelos

| Modelo | Exactitud | F1 | Overfitting? |
|--------|-----------|----|--------------|
| Regresión Logística | ~76% | ~77% | Underfitting leve – modelo demasiado simple para relaciones no lineales |
| Random Forest | ~87% | ~88% | Sin overfitting evidente – buen balance train/test |

**¿Cuál es mejor?** Random Forest supera en todas las métricas. Su capacidad de capturar interacciones no lineales (ej. `contract` × `tenure`) le da ventaja sobre la regresión logística en este dataset.

**Recall en Random Forest (94.9%):** Detecta casi todos los clientes que van a cancelar. En el contexto de churn esto es crítico: es mejor generar algunas falsas alarmas que dejar escapar clientes en riesgo.
