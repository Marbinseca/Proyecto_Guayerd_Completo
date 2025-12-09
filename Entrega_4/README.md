# Guía de Visualización del Dashboard Power BI

Este documento describe los pasos necesarios para visualizar el reporte de Power BI integrado en el notebook `powerbi.ipynb`.

## 📋 Descripción

El archivo `powerbi.ipynb` permite visualizar un reporte interactivo de Power BI directamente dentro de un entorno Jupyter Notebook. Utiliza la librería `powerbiclient` para autenticarse y renderizar el reporte.

## 🛠 Prerrequisitos

Para ejecutar el notebook correctamente, necesitas tener instaladas las siguientes librerías de Python. Puedes instalarlas ejecutando:

```bash
pip install powerbiclient ipython
```

## 🚀 Pasos para la Visualización

Sigue estos pasos en el notebook:

### 1. Importación de Librerías

La primera celda importa las librerías necesarias (`powerbiclient`, `IPython`) y configura el manejo de advertencias.

### 2. Autenticación

El notebook utiliza **Device Code Login** para la autenticación.

- Al ejecutar la celda de autenticación, aparecerá un código y una URL.
- Debes ingresar a [microsoft.com/devicelogin](https://microsoft.com/devicelogin) e introducir el código proporcionado.
- Inicia sesión con tu cuenta de Microsoft/Power BI.

### 3. Configuración del Reporte

El notebook ya está configurado con los IDs necesarios para visualizar el reporte específico "Aurelion".

- **Group ID:** `be11ef88-abee-4f1a-b0e2-8101497ffff5`
- **Report ID:** `41c29025-6c59-44e2-866d-03924b5ad556`

Si necesitas visualizar otro reporte, deberás modificar estas variables con los IDs correspondientes.

### 4. Creación del Objeto Reporte

El código crea una instancia de la clase `Report` utilizando los IDs configurados y la autenticación realizada. Si todo es correcto, verás un mensaje de "✅ Objeto Report creado correctamente".

### 5. Visualización

La última celda utiliza un widget y estilos CSS personalizados para mostrar el reporte en un iframe dentro del notebook. Ejecuta esta celda para ver e interactuar con el dashboard.

## 📄 Documentación del Análisis

Para ver un resumen ejecutivo de los hallazgos y conclusiones del dashboard, consulta el archivo [DOCUMENTACION.md](./DOCUMENTACION.md).
