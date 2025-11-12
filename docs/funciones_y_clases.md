# Funciones y Clases

Este documento detalla las funciones y clases principales utilizadas en el **Pipeline de Detección de Anomalías en Consumo Eléctrico**. Cada sección incluye una breve descripción de la funcionalidad y los métodos disponibles.

## 1. Clase: `AnomalyDetectionPipeline`

- **Descripción:** Clase principal que gestiona el flujo de trabajo del pipeline de detección de anomalías.

### Métodos:

- **`__init__(self, db_config: dict, upload_results: bool = True, output_csv: bool = False, output_report: bool = True)`**

  - **Descripción:** Inicializa la clase con la configuración de la base de datos y opciones de salida.
  - **Parámetros:**
    - `db_config`: Diccionario con la configuración de la base de datos.
    - `upload_results`: Indica si se deben subir los resultados a la base de datos.
    - `output_csv`: Indica si se deben generar archivos CSV de salida.
    - `output_report`: Indica si se debe generar un reporte de salida.

- **`detect_anomalies(self)`**
  - **Descripción:** Método principal que ejecuta el proceso de detección de anomalías.
  - **Funcionamiento:** Obtiene datos de la base de datos, calcula residuales y detecta anomalías.

## 2. Clase: `DatabaseManager`

- **Descripción:** Clase encargada de gestionar la conexión y operaciones con la base de datos.

### Métodos:

- **`__init__(self, config: dict)`**
  - **Descripción:** Inicializa la conexión a la base de datos utilizando la configuración proporcionada.
- **`get_API_token(self)`**

  - **Descripción:** Obtiene un token de acceso para la API.

- **`create_run_in_db(self, access_token)`**

  - **Descripción:** Crea un registro de ejecución en la base de datos.

- **`update_run_status(self, run_id, access_token, status, message)`**
  - **Descripción:** Actualiza el estado de una ejecución en la base de datos.

## 3. Clase: `DataManipulation`

- **Descripción:** Clase que contiene funciones para la manipulación y organización de datos.

### Métodos:

- **`load_data(self, file_path: str)`**

  - **Descripción:** Carga datos desde un archivo CSV.
  - **Parámetros:**
    - `file_path`: Ruta del archivo CSV a cargar.

- **`standardize_data(self, data)`**
  - **Descripción:** Estandariza los datos para asegurar su calidad y consistencia.

## 4. Clase: `AnomalyDetector`

- **Descripción:** Clase contenedora que orquesta la ejecución de los tres tipos de detección (T1, T2, T3). Instancia y delega en las clases específicas de cada tipo de anomalía ubicadas en `anomaly_detector/t1_0_negative`, `anomaly_detector/t2_series_break` y `anomaly_detector/t3_cycle_break`.

### Método principal:

- `detect_anomalies(self, original_data: pd.DataFrame) -> dict`
  - **Descripción:** Punto de entrada que recibe el dataset completo y devuelve un diccionario con resultados por tipo: `{"t1": df_t1, "t2": df_t2, "t3": df_t3}`. Valida esquema mínimo (`sum_id`, `fecha`, `mwh`, `cons_id` / `consumo` según uso) y gestiona paralelismo / llamadas a submódulos.

---

### Subclase: `T1_0_Negative` (anomaly_detector/t1_0_negative/algorithm.py)

- **Descripción:** Detecta valores cero o negativos y violaciones de umbrales simples.

- `__init__(self)`

  - Inicializa parámetros desde `parameters.py` (`k`, `f`, `delta`, `min_threshold`, `max_threshold`).

- `detect_anomalies(self, original_data: pd.DataFrame) -> pd.DataFrame`

  - **Descripción:** Devuelve DataFrame con filas marcadas como T1 (columnas mínimas: `sum_id`, `fecha`, `mwh`, `cons_id`, `anomaly_type`, `detail`).

- Métodos auxiliares:
  - `_check_columns(self, df: pd.DataFrame) -> None` — valida columnas requeridas.
  - `_identify_negatives(self, df: pd.DataFrame) -> pd.DataFrame` — detecta mwh <= 0.
  - `_apply_thresholds(self, df: pd.DataFrame) -> pd.DataFrame` — aplica min/max thresholds y marca violaciones.
  - `_format_output(self, df: pd.DataFrame) -> pd.DataFrame` — estandariza salida.

---

### Subclase: `T2_SeriesBreak` (anomaly_detector/t2_series_break/algorithm.py)

- **Descripción:** Detecta rupturas en series usando Median/MAD y modelos Isolation Forest. Maneja entrenamiento / carga de pickles.

- `__init__(self)`

  - Carga parámetros desde `paramaters.py` y rutas a `IF_pickle_objects`.

- `detect_anomalies(self, original_data: pd.DataFrame) -> pd.DataFrame`

  - Ejecuta pipeline T2 completo y devuelve DataFrame con detecciones T2.

- Métodos principales:

  - `run_median_MAD_all(self, original_data: pd.DataFrame) -> pd.DataFrame`
    - Aplica algoritmo robusto (median ± k \* MAD) para todos los `sum_id`.
  - `run_median_MAD_single(self, original_data: pd.DataFrame, sum_id, mode: str="Anomaly") -> pd.DataFrame`
    - Versión por `sum_id`.
  - `run_IF_all(self, original_data: pd.DataFrame) -> pd.DataFrame`
    - Aplica Isolation Forest para todos los `sum_id` (usa pickles si existen).
  - `run_IF_single(self, original_data: pd.DataFrame, sum_id) -> pd.DataFrame`
    - Versión por `sum_id` que carga modelo pickle correspondiente (o entrena si no existe).
  - `train_all_IF(self, original_data: pd.DataFrame, **train_kwargs) -> dict`
    - Entrena modelos IF por `sum_id` y guarda `.pkl` en `training/IF_pickle_objects` (o la ruta configurada).
  - `train_single_IF(self, original_data: pd.DataFrame, sum_id, **train_kwargs) -> object`
    - Entrena y devuelve modelo para un `sum_id`.
  - Métodos utilitarios:
    - `preprocess_data(self, df: pd.DataFrame) -> pd.DataFrame` — limpieza y feature engineering.
    - `cyclical_encode(self, df: pd.DataFrame, col: str, period: int) -> pd.DataFrame` — codifica atributos cíclicos.
    - `scale_mwh_per_week(self, df: pd.DataFrame) -> pd.DataFrame` — escalado robusto.
    - `mad_threshold(self, scores: np.ndarray, k: float) -> float` — calcula umbral con MAD.
    - `get_optimal_threshold(self, scores, target_n: int) -> float` — heurística para seleccionar umbral.

- Entradas/Salidas: espera `original_data` con columnas mínimas (`sum_id`, `fecha`, `mwh`). Salida con `sum_id`, `fecha`, `score`, `is_anomaly`, `anomaly_type`, `detail`.

---

### Subclase: `T3_CycleBreak` (anomaly_detector/t3_cycle_break/algorithm.py)

- **Descripción:** Detecta cambios en patrones cíclicos usando descomposición MSTL y estadísticas de residuales precomputadas (CSV por `sum_id` en `residuals_stats/`).

- `__init__(self)`

  - Carga `t3_params` desde `parameters.py` y ruta `residuals_stats`.

- `detect_anomalies(self, original_data: pd.DataFrame) -> pd.DataFrame`

  - Orquesta ejecución MSTL y detección de cambios de ciclo para todos los `sum_id`.

- Métodos principales:

  - `run_MSTL_all(self, original_data: pd.DataFrame) -> pd.DataFrame`
    - Ejecuta MSTL y calcula residuales para todos los `sum_id`.
  - `run_MSTL_single(self, original_data: pd.DataFrame, sum_id) -> pd.DataFrame`
    - MSTL para un solo `sum_id`.
  - `_mstl_weekly_amplitude(self, y: pd.Series, periods: list=[4*24, 4*24*7], span_weeks: int=8) -> pd.Series`
    - Estima amplitud semanal y componente cíclica.
  - `_compute_CI(self, result: pd.DataFrame) -> pd.DataFrame`
    - Calcula intervalos de confianza de residuales.
  - `calculate_res_stats_all(self, original_data: pd.DataFrame, out_folder: str=None) -> None`
    - Calcula y guarda CSV de estadísticas residuales por `sum_id` en `MSTL_residual_stats` (o carpeta configurada).
  - `calculate_res_stats_single(self, original_data: pd.DataFrame, sum_id, out_file: str=None) -> pd.DataFrame`
    - Versión por `sum_id`.
  - Métodos auxiliares:
    - `_preprocess_data(self, original_data: pd.DataFrame) -> pd.DataFrame` — asegura frecuencia, rellena huecos.
    - `_detect_cycle_change(self, residuals: pd.Series, res_stats: pd.DataFrame, k: float) -> pd.DataFrame` — compara residuales con estadísticas para marcar cambios.
    - `_load_residual_stats(self, sum_id) -> pd.DataFrame` — carga CSV correspondiente desde `residuals_stats/`.

- Entradas/Salidas: espera `original_data` con `sum_id`, `fecha`, `mwh`. Salida con `sum_id`, `fecha`, `residual`, `ci_lower`, `ci_upper`, `is_anomaly`, `anomaly_type`, `detail`.

---

Notas finales:

- Todas las subclases devuelven DataFrames con columnas estandarizadas para facilitar la combinación posterior por la pipeline (`sum_id`, `fecha`, `anomaly_type`, `detail`, `score`/`residual` según corresponda).
- Métodos de entrenamiento (IF, cálculo de residual stats) están contemplados en T2/T3 y guardan artefactos en las carpetas `IF_pickle_objects/` y `residuals_stats/` respectivamente.

## Resumen

Estas clases y métodos forman la base del pipeline de detección de anomalías, permitiendo la carga, procesamiento y análisis de datos de consumo eléctrico. Asegúrate de revisar cada clase y método para comprender su funcionalidad y cómo se integran en el flujo de trabajo general del sistema.
