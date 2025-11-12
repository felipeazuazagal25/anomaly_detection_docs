# Entrenamiento de Modelos

El pipeline de detección de anomalías permite el reentrenamiento de modelos y el cálculo de estadísticas de residuales. A continuación se describen los pasos necesarios para llevar a cabo el entrenamiento de los modelos de detección de anomalías.

## Requisitos Previos

Antes de comenzar el proceso de entrenamiento, asegúrate de tener los siguientes elementos:

1. **Datos Base:**  
   Necesitas un archivo CSV con los datos de consumo eléctrico en la ruta `training/const_real_and_other_full.csv`. Este archivo debe contener las siguientes columnas:

   - `sum_id`: Identificador del punto de medición.
   - `fecha`: Fecha de la medición.
   - `consumo`: Valor de consumo eléctrico.

2. **Scripts de Entrenamiento:**  
   Asegúrate de tener los scripts de entrenamiento disponibles en la carpeta `training/`.

## Tipos de Entrenamiento

### 1. Reentrenamiento de Isolation Forest (Series Breaks - Tipo 2)

- **Script:** `t2_isolation_forest.py`
- **Descripción:** Este script entrena un modelo Isolation Forest para detectar rupturas en las series temporales.
- **Salida:** Archivos `.pkl` generados que contienen el modelo entrenado.
- **Ubicación de salida:** Los archivos `.pkl` deben ser reemplazados en la carpeta `anomaly_detector/t2_series_break/IF_pickle_objects`.

#### Pasos para el Reentrenamiento:

1. Ejecuta el script desde la terminal:

   ```bash
   python training/t2_isolation_forest.py
   ```

2. Una vez completado, copia los archivos `.pkl` generados a la carpeta correspondiente.

### 2. Re-cálculo de Estadísticas de Residuales (Cycle Breaks - Tipo 3)

- **Script:** `t3_residual_stats.py`
- **Descripción:** Este script calcula las estadísticas de residuales necesarias para la detección de cambios en ciclos de consumo.
- **Salida:** Archivos `.csv` con las estadísticas de residuales.
- **Ubicación de salida:** Los archivos `.csv` generados deben ser reemplazados en la carpeta `anomaly_detector/t3_cycle_break/residuals_stats`.

#### Pasos para el Re-cálculo:

1. Ejecuta el script desde la terminal:

   ```bash
   python training/t3_residual_stats.py
   ```

2. Una vez completado, copia los archivos `.csv` generados a la carpeta correspondiente.

## Resultados

Los resultados del entrenamiento se almacenarán en las carpetas designadas. Asegúrate de revisar los archivos de log generados (`t2_IF_training_log.txt` y otros) para obtener detalles sobre el proceso de entrenamiento y cualquier advertencia o error que pueda haber ocurrido.

Este proceso garantiza que el pipeline utilice los modelos y estadísticas más recientes para la detección de anomalías en el consumo eléctrico.
