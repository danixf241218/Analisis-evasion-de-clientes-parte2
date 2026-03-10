# Analisis-evasion-de-clientes-parte2
En este reposotiorio se muestran los datos en un archivo .csv y el scriptt de analisis de datos.
# Procedimiento

## 1. Descarga de archivos
- Descargué el archivo **.csv** desde la carpeta `datos`.
- Descargué el archivo **.ipynb`.
- Importé ambos archivos a **Google Colab**.

## 2. Importación de librerías

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.ensemble import RandomForestClassifier

from sklearn.metrics import (
    accuracy_score, precision_score, recall_score,
    f1_score, confusion_matrix, classification_report,
    ConfusionMatrixDisplay
)

from sklearn.utils import resample
 ```

## 3.  📡 TelecomX – Predicción de Cancelación de Clientes (Churn)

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


## Normalización / Estandarización
se analizan y normalizan los datos para iniciar 
| Modelo | Requiere normalización | Razón |
|--------|----------------------|-------|
| Regresión Logística | ✅ Sí | Optimización por gradiente sensible a escala |
| KNN | ✅ Sí | Basado en distancias euclidianas |
| Random Forest | ❌ No | Basado en particiones binarias de árboles |
| Decision Tree | ❌ No | Invariante a transformaciones monotónicas |

Se aplica **`StandardScaler`** (media=0, std=1) solo para los modelos que lo requieren.


###  Análisis Crítico de Modelos
Random Forest con F1-Score ~88% y Recall ~95% es el modelo más robusto para este problema. Se recomienda usar random forest por su capacidad de detectar la gran mayoría de clientes en riesgo antes de que cancelen, el modelo detecta casi 95 de cada 100 clientes que van a cancelar, lo que permite actuar antes de que se vayan.

### Para ejecutar primero descargue el .csv de la carpeta de datos, luego el 

