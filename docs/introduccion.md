# Introducción

El **Pipeline de Detección de Anomalías en Consumo Eléctrico** es una herramienta diseñada para identificar patrones anómalos en series temporales de datos de consumo eléctrico. Este sistema es crucial para empresas y organizaciones que buscan optimizar su consumo energético, detectar fraudes o fallos en el sistema, y mejorar la eficiencia operativa.

## Objetivos del Proyecto

El objetivo principal de este proyecto es proporcionar un flujo de trabajo automatizado que permita:

- **Procesar datos históricos** de consumo eléctrico de múltiples puntos de medición (`sum_id`).
- **Detectar anomalías** en los datos utilizando técnicas avanzadas de análisis de datos y modelos de machine learning.
- **Registrar y almacenar** los resultados de la detección en una base de datos para su posterior análisis y auditoría.

## Funcionalidades Clave

El pipeline incluye varias funcionalidades esenciales:

- **Carga y estandarización de datos:** Importa y normaliza los datos de consumo eléctrico para asegurar su calidad y consistencia.
- **Detección de anomalías:** Utiliza diferentes algoritmos para identificar tres tipos principales de anomalías:
  - **Hard Constraints:** Violaciones de restricciones predefinidas.
  - **Series Breaks:** Cambios abruptos en las series temporales.
  - **Cycle Changes:** Alteraciones en los patrones cíclicos de consumo.
- **Exportación de resultados:** Genera reportes detallados y exporta los resultados de la detección para su análisis.
- **Registro de logs:** Mantiene un registro detallado de todas las operaciones realizadas durante el procesamiento de datos.

Este documento proporciona una guía completa sobre cómo utilizar el pipeline, sus características, estructura y cómo contribuir al proyecto. A través de esta herramienta, se busca facilitar la identificación de anomalías y mejorar la toma de decisiones en la gestión del consumo eléctrico.
