# Estructura del Proyecto

La estructura del proyecto está organizada en varias carpetas y archivos que facilitan la gestión y el mantenimiento del pipeline de detección de anomalías en consumo eléctrico. A continuación se detalla la organización de los archivos y carpetas:

```
/pipeline
    __init__.py
    pipeline.py

/database_manager
    __init__.py
    db_manager.py
    queries.py

/data_organizer
    __init__.py
    columns_models.py
    data_organizer.py

/anomaly_detector
    __init__.py
    general.py
    t1_0_negative/
        __init__.py
        algorithm.py
        parameters.py
    t2_series_break/
        __init__.py
        algorithm.py
        parameters.py
        IF_pickle_objects/
    t3_cycle_break/
        __init__.py
        algorithm.py
        parameters.py
        residuals_stats/
```

## Descripción de las Carpetas y Archivos

### 1. `pipeline/`

Contiene la lógica principal del pipeline de detección de anomalías.

- **`pipeline.py`:** Archivo principal que implementa la clase `AnomalyDetectionPipeline`, que gestiona el flujo de trabajo del pipeline.

### 2. `database_manager/`

Gestiona la conexión y las operaciones con la base de datos.

- **`db_manager.py`:** Contiene la clase `DatabaseManager`, que maneja las interacciones con la base de datos y la API.
- **`queries.py`:** Define las consultas SQL utilizadas en el pipeline.

### 3. `data_organizer/`

Contiene modelos y funciones para organizar y manipular los datos.

- **`data_organizer.py`:** Implementa funciones para la carga y estandarización de datos.

### 4. `anomaly_detector/`

Contiene los algoritmos de detección de anomalías y sus parámetros.

- **`general.py`:** Funciones generales para la detección de anomalías.
- **`t1_0_negative/`:** Implementaciones para el primer tipo de anomalía.
- **`t2_series_break/`:** Implementaciones para la detección de rupturas en series temporales.
- **`t3_cycle_break/`:** Implementaciones para la detección de cambios en ciclos de consumo.

Cada carpeta de tipo de anomalía contiene su propio archivo de algoritmo y parámetros, así como cualquier archivo adicional necesario para su funcionamiento.
