# Uso del Pipeline de Detección de Anomalías

El **Pipeline de Detección de Anomalías en Consumo Eléctrico** está diseñado para ser fácil de usar. A continuación se describen los pasos necesarios para ejecutar el pipeline y cómo interactuar con él.

## Requisitos Previos

Antes de ejecutar el pipeline, asegúrate de haber completado los siguientes pasos:

1. **Instalación de Dependencias:**  
   Asegúrate de haber instalado todas las dependencias necesarias ejecutando:

   ```bash
   pip install -r requirements.txt
   ```

2. **Configuración de Variables de Entorno:**  
   Crea un archivo `.env` en la raíz del proyecto y define las siguientes variables:

   ```
   DB_HOST=tu_host
   DB_NAME=tu_nombre_de_base_de_datos
   DB_USER=tu_usuario
   DB_PASS=tu_contraseña
   DB_PORT=tu_puerto (opcional, por defecto es 5432)
   DB_SSL_CERT=ruta/a/tu/certificado_ssl
   ```

3. **Preparación de Datos:**  
   Asegúrate de que los datos de consumo eléctrico estén disponibles en el formato CSV requerido y ubicados en la carpeta `training/`.

## Ejecución del Pipeline

Para ejecutar el pipeline, sigue estos pasos:

1. Abre una terminal y navega hasta la carpeta del proyecto.

2. Ejecuta el script principal `main.py` con el siguiente comando:

   ```bash
   python main.py
   ```

3. El pipeline comenzará a ejecutarse y mostrará mensajes en la consola indicando el progreso. Se realizarán las siguientes acciones:

   - Conexión a la base de datos.
   - Carga de datos de consumo eléctrico.
   - Detección de anomalías.
   - Exportación de resultados a la base de datos.

4. Al finalizar, el pipeline generará un mensaje indicando que ha terminado su ejecución.

## Resultados

Los resultados de la detección de anomalías se almacenarán en la base de datos configurada. Revisa los logs generados para obtener detalles sobre el procesamiento y cualquier anomalía detectada.

## Ejemplo de Uso

Aquí hay un ejemplo de cómo se vería la ejecución en la terminal:

```
Initiating program.
Pipeline finished. Closing program...
```

Asegúrate de revisar los resultados en la base de datos y en los archivos exportados para validar la detección de anomalías.
