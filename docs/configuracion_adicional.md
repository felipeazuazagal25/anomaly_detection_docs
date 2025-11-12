# Configuración Adicional

Para garantizar el correcto funcionamiento del **Pipeline de Detección de Anomalías en Consumo Eléctrico**, es necesario realizar algunas configuraciones adicionales. A continuación se detallan los pasos necesarios:

## 1. Configuración del Certificado SSL para la Base de Datos MySQL

Si estás utilizando una base de datos MySQL que requiere conexión segura, debes configurar el certificado SSL.

- **Ruta del Certificado:** Coloca el certificado SSL en la carpeta `configs/certificates`.
- **Variable de Entorno:** Asegúrate de que la variable de entorno `DB_SSL_CERT` apunte correctamente a este archivo en tu archivo `.env`.

## 2. Archivos `.pkl` para Detección de Anomalías Tipo 2 (Series Breaks)

Para la detección de anomalías del tipo 2, se requieren archivos `.pkl` que contienen los modelos entrenados.

- **Ubicación:** Estos archivos deben ser cargados en la carpeta `anomaly_detector/t2_series_break/IF_pickle_objects`.
- **Generación:** Puedes generar estos archivos ejecutando el script `t2_isolation_forest.py` en la carpeta `training/`.

## 3. Archivos `.csv` para Estadísticas de Residuales (Cycle Breaks)

Para la detección de anomalías del tipo 3, se necesitan archivos `.csv` que contienen las estadísticas de residuales.

- **Ubicación:** Estos archivos deben ser cargados en la carpeta `anomaly_detector/t3_cycle_break/residuals_stats`.
- **Generación:** Puedes generar estos archivos ejecutando el script `t3_residual_stats.py` en la carpeta `training/`.

## Resumen

Asegúrate de seguir estos pasos de configuración adicional para que el pipeline funcione correctamente. La correcta configuración de los certificados SSL y la carga de los archivos necesarios son esenciales para la detección precisa de anomalías en el consumo eléctrico.
