# 🚀 Proyecto Integral de Ciencia de Datos - Tienda Aurelion

![Status](https://img.shields.io/badge/Status-Completado-success)
![Python](https://img.shields.io/badge/Python-3.7%2B-blue)
![PowerBI](https://img.shields.io/badge/PowerBI-Dashboard-yellow)

Bienvenido al repositorio oficial del **Proyecto Guayerd - Tienda Aurelion**. Este proyecto representa un ciclo completo de Ciencia de Datos, desde la ingeniería de datos (ETL) hasta el análisis avanzado (Machine Learning) y la visualización de negocios (Business Intelligence).

El objetivo principal es transformar los datos transaccionales de la "Tienda Aurelion" en conocimiento accionable para optimizar ventas, segmentar clientes y predecir comportamientos de compra.

---

## 📂 Estructura del Proyecto

El repositorio está organizado en 4 entregas secuenciales que simulan el flujo de trabajo real de un equipo de datos:

### 📁 [Entrega 1: Onboarding y Documentación](./Entrega_1)

_Punto de partida del proyecto._

- Contiene el **Visor de Documentación**, una herramienta de consola para explorar la estructura de la base de datos.
- Incluye manuales de uso y diagramas de flujo iniciales.

### 📁 [Entrega 2: Ingeniería de Datos (ETL)](./Entrega_2)

_Limpieza y preparación de datos._

- **`aurelionETL.ipynb`**: Notebook principal donde se realiza la extracción, transformación y carga de datos.
- Generación de la base de datos optimizada `aurelion.duckdb`.

### 📁 [Entrega 3: Análisis y Machine Learning](./Entrega_3)

_El corazón analítico del proyecto._

- **`01_market_basket_analysis.ipynb`**: Reglas de asociación para descubrir qué productos se venden juntos.
- **`02_segmentacion_clientes_KMeans.ipynb`**: Clustering de clientes utilizando algoritmos no supervisados.
- **`02_segmentacion_clientes_RFM.ipynb`**: Segmentación tradicional basada en reglas de negocio (Recencia, Frecuencia, Monto).
- **`03_prediccion_churn.ipynb`**: Modelo predictivo para detectar clientes en riesgo de abandono.
- **`04_prediccion_ltv.ipynb`**: Predicción del valor de vida del cliente (Lifetime Value).
- **`05_geoanalitica.ipynb`**: Análisis espacial de las ventas.
- **`06_regresion_lineal_precios.ipynb`**: Modelado de precios.
- **`DOCUMENTACION.md`**: Informe técnico detallado con todos los hallazgos estadísticos.

### 📁 [Entrega 4: Business Intelligence](./Entrega_4)

_Visualización para la toma de decisiones._

- **`Aurelion_Dashboard.pbix`**: Tablero interactivo de Power BI con KPIs comerciales, análisis de ventas y resultados de los modelos.

---

## 🛠️ Tecnologías Utilizadas

Este proyecto ha sido desarrollado utilizando un stack moderno de Ciencia de Datos:

- **Lenguaje**: Python 3.x
- **Análisis y Manipulación**: `pandas`, `numpy`
- **Base de Datos**: `duckdb` (SQL analítico embebido)
- **Machine Learning**: `scikit-learn`, `mlxtend` (para Market Basket Analysis)
- **Visualización de Datos**: `matplotlib`, `seaborn`
- **Business Intelligence**: Microsoft Power BI
- **Entorno de Desarrollo**: Jupyter Notebooks

---

## ⚙️ Instalación y Requisitos

Para ejecutar los notebooks de este proyecto, necesitarás instalar las siguientes dependencias. Se recomienda utilizar un entorno virtual.

```bash
# Crear entorno virtual (opcional)
python -m venv venv
source venv/bin/activate  # En Windows: venv\Scripts\activate

# Instalar librerías principales
pip install pandas numpy scikit-learn matplotlib seaborn duckdb mlxtend openpyxl
```

### ☁️ Opción Sin Instalación: Google Colab

Si prefieres no instalar nada en tu computadora, puedes ejecutar todo el proyecto en la nube utilizando **Google Colab**.

#### 1. Instalar la extensión en VS Code (Opcional pero recomendado)

Para una integración fluida, instala la extensión **"Google Colab"** en Visual Studio Code.

1. Ve a la pestaña de Extensiones (Ctrl+Shift+X).
2. Busca "Google Colab" (publicada por Google).
3. Instálala.

#### 2. Cómo ejecutar los notebooks

1. Sube la carpeta `Entrega_2` y `Entrega_3` a tu **Google Drive**.
2. Abre cualquier archivo `.ipynb` en VS Code.
3. Si tienes la extensión instalada, verás una opción o botón para **"Open in Colab"**.
4. Al abrirse en el navegador, deberás ejecutar la siguiente celda al inicio para instalar las librerías necesarias en la nube:

```python
!pip install duckdb mlxtend
```

> **Nota**: Asegúrate de subir también el archivo de base de datos `aurelion.duckdb` (o generarlo allí mismo ejecutando el ETL) para que los análisis funcionen.

---

## 🚀 Guía de Ejecución (Pipeline Sugerido)

Para reproducir los resultados desde cero, sigue este orden:

1. **Preparar los Datos**:
   Ejecuta el notebook `Entrega_2/aurelionETL.ipynb`. Esto procesará los datos crudos y generará el archivo de base de datos limpio necesario para los análisis.
2. **Correr los Modelos**:
   Navega a la carpeta `Entrega_3` y ejecuta los notebooks según tu interés. Se recomienda empezar por el análisis exploratorio o la segmentación (`02_segmentacion_clientes_KMeans.ipynb`).
3. **Explorar el Dashboard**:
   Abre el archivo `Entrega_4/Aurelion_Dashboard.pbix` en Power BI Desktop para interactuar con los gráficos y métricas finales.

---

## 💡 Resumen de Hallazgos Clave

Algunos de los insights más relevantes descubiertos durante el análisis:

- **Segmentación de Clientes**: Se identificaron 3 perfiles claros de comportamiento (Élite, VIP y Riesgo) mediante K-Means, superando la precisión de la segmentación manual RFM.
- **Patrones de Compra**: El análisis de canasta reveló asociaciones fuertes, como la compra conjunta de "Coca Cola" y "Cerveza Negra", útil para estrategias de cross-selling.
- **Predicción de Fuga**: El modelo de Churn permite identificar con alta probabilidad a los clientes que están por abandonar la tienda, permitiendo acciones preventivas.
- **Concentración de Ventas**: Se confirmó que un pequeño porcentaje de productos y clientes genera la mayoría de los ingresos (Principio de Pareto).

---

## ✒️ Autores

**Proyecto Guayerd**
Desarrollado por M**seca** como parte del programa de Fundamentos de Inteligencia Artificial.

---

_Este README sirve como documentación central del repositorio. Para detalles técnicos específicos de cada modelo, por favor consultar los notebooks individuales y la documentación interna en `Entrega_3`._
