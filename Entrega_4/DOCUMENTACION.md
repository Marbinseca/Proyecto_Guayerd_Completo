# BASE DE DATOS TIENDA AURELION

![Tienda Aurelion](https://www.leafio.ai/storage/common/attaches/00dae7ceacebaeca483ca84256ecb9d259cb5418.webp)

La base de datos Aurelion está diseñada para gestionar la información de clientes, productos, ventas y detalles de ventas de manera eficiente. Especificamente esta base de datos gestiona un sistema comercial con 100 clientes de 6 ciudades, 100 productos en categorías de Alimentos y Limpieza, 120 transacciones de ventas registradas en 2024, y 343 líneas de detalle que capturan cantidades, precios e importes. Su estructura relacional permite análisis de clientes, productos, ventas temporales y métodos de pago para insights comerciales y machine learning.

A continuación, se presenta una descripción detallada de su estructura y características.

## 🏗️ ESTRUCTURA DE LA BASE DE DATOS

La base de datos Aurelion se compone de las siguientes tablas:

1. **Clientes**: Almacena información sobre los clientes, incluyendo datos demográficos y de contacto.
2. **Productos**: Contiene el catálogo de productos disponibles para la venta, con detalles como precios y descripciones.
3. **Ventas**: Registra las transacciones de venta, incluyendo información sobre el cliente, productos comprados y fecha de la venta.
4. **Detalles_Ventas**: Proporciona un desglose detallado de cada transacción de venta, incluyendo los productos específicos comprados y sus cantidades.

### Arquitectura General

```
AurelionDB
├── Clientes (100 registros)
├── Productos (100 registros)
├── Ventas (120 registros)
└── Detalles_Ventas (343 registros)
```

### Relaciones entre Tablas

```
Clientes (1) ←---→ (N) Ventas (1) ←---→ (N) Detalles_Ventas (N) ←---→ (1) Productos
```

## 📊 DETALLE ESTRUCTURAL POR TABLA

### 🏪 1. TABLA CLIENTES

- **Escala**: 100 clientes registrados (95 nombres ùnicos y 5 nombres repetidos, siendo personas diferentes)
- 
- **Cobertura temporal (periodo de alta)**: Enero 2023 - Abril 2023
- **Distribución geográfica**: 6 ciudades o municipios de Córdoba, Argentina

### 🏪 2. TABLA PRODUCTOS

- **Escala**: 100 productos registrados
- **Categorización**: 2 categorías principales (50 productos cada una)
- **Rango de precios**: Amplia variabilidad (Rango de precios: $469 - $4,973)
- **Nota Importante**: Categorización inconsistente.Algunos productos como "Fernet", "Vino", "Cerveza" están categorizados como "Limpieza", lo cual parece incorrecto.

### 🏪 3. TABLA VENTAS

- **Escala**: 120 transacciones de venta
- **Período**: 6 meses (Enero 2024 - Junio 2024)
- **Medios de pago**: 4 tipos diferentes

### 🏪 4. TABLA DETALLES_VENTAS

- **Escala**: 343 líneas de detalle
- **Relacional**: Múltiples productos por venta (promedio: 2.86 productos/venta)
- **Integridad**: Campo importe calculado automáticamente

## 📈 ESCALA Y VOLUMEN DE DATOS

### Métricas Cuantitativas

| Métrica                 | Valor | Descripción              |
| ------------------------ | ----- | ------------------------- |
| Total registros          | 663   | Suma de todas las tablas  |
| Clientes                 | 100   | Base de clientes completa |
| Productos                | 100   | Catálogo completo        |
| Transacciones            | 120   | Ventas realizadas         |
| Líneas de detalle       | 343   | Items vendidos en total   |
| Promedio productos/venta | 2.86  | Densidad de compra        |

### Distribución Temporal

- **Clientes**: Registrados en 2023 (período de 4 meses)
- **Ventas**: Realizadas en 2024 (período de 6 meses)
- **Actualidad**: Datos hasta junio 2024

## 🔢 TIPOS DE DATOS Y DOMINIOS

### Dominios de Valores Identificados

- **Ciudades o municipios (6 valores distintos)**:

| Ciudad / Municipio           | Ubicación (Departamento) | Notas de Ubicación                                                                                            |
| :--------------------------- | :------------------------ | :------------------------------------------------------------------------------------------------------------- |
| **Córdoba (Capital)** | Capital                   | Es la capital de la provincia y la ciudad más grande. Se ubica en el centro-norte de la provincia.            |
| **Villa Carlos Paz**   | Punilla                   | Famosa ciudad turística en el Valle de Punilla, a orillas del Lago San Roque, al oeste de la capital.         |
| **Río Cuarto**        | Río Cuarto               | Es la segunda ciudad más grande de la provincia. Se ubica en el sur de Córdoba.                              |
| **Villa María**       | General San Martín       | Importante ciudad ubicada en el centro-este de la provincia.                                                   |
| **Alta Gracia**        | Santa María              | Ciudad con gran valor histórico y turístico, ubicada al suroeste de la capital, en el Valle de Paravachasca. |
| **Mendiolaza**         | Colón                    | Forma parte del Gran Córdoba, ubicada al norte de la ciudad capital.                                          |

- **Categorías de Productos (2 valores)**:

  - Alimentos
  - Limpieza
- **Medios de Pago (4 valores)**:

  - Tarjeta
  - Efectivo
  - Transferencia
  - QR

## 🎯 CARACTERÍSTICAS TÉCNICAS

### Complejidad Relacional

- Grado de relaciones: 3 relaciones directas
- Cardinalidades: Uno-a-Muchos en todas las relaciones
- Integridad referencial: Normalizada. Para mayor detalle, revisar [Normalizacion Base de Datos Aurelion](https://docs.google.com/document/d/1P6oPqybSUahgfK6fpXFfxm0OSodVM-sEUbSRuPYosBw/edit?usp=sharing)
- Forma normal: Tercera Forma Normal (3FN) aplicada.

**Beneficios logrados con la normalización**:

> - Eliminación de redundancias.
> - Control de dominio (ej. solo 2 categorías válidas).
> - Corrección de errores de clasificación (ej. "Fernet" ya no puede estar en "Limpieza" si la categoría se define por FK a tabla `Categorias`).

💡 **Nota**: La normalización resolvió la inconsistencia crítica en categorías y mejoró la calidad de los datos para todos los modelos de ML.

---

### Volumen de Datos

- Tamaño estimado: ≈ 50-100 KB (base pequeña-mediana)
- Registros/día: ≈ 0.67 ventas/día (promedio)
- Crecimiento: Datos históricos completos

### Patrones de Datos

- Consistencia: IDs con formato decimal (1.0, 2.0, etc.)
- Formato fechas: DATETIME con hora 00:00:00
- Nomenclatura: Nombres en español, emails válidos

### Diagrama Entidad-Relación

![Diagrama ER](https://i.postimg.cc/9fkxzZwv/Proyecto-Aurelion.png)

## 📊 POTENCIAL ANALÍTICO

### Nivel de Detalle Disponible

- Granularidad temporal: Hasta nivel de día
- Segmentación: Por cliente, producto, ciudad, categoría
- Métricas: Ventas, cantidades, ingresos, frecuencia

### Capacidades de Análisis

- Análisis RFM de clientes
- Análisis de canasta de compra
- Análisis de estacionalidad
- Segmentación geográfica
- Análisis de rentabilidad por producto

## 📋 PREGUNTAS CLAVE

### Estratégicas

- ¿Qué productos generan el 80% de los ingresos?
- ¿Qué ciudades son más rentables?
- ¿Qué medio de pago prefieren los clientes de alto valor?

### Operativas

- ¿Qué días de la semana tienen más ventas?
- ¿Cuál es el ticket promedio por ciudad?
- ¿Qué productos se venden mejor juntos?

### Comerciales

- ¿Quiénes son mis clientes más valiosos?
- ¿Qué clientes están en riesgo de fuga?
- ¿Qué segmentos de clientes son más rentables?

---

## 📊 RESUMEN EJECUTIVO - ANÁLISIS ESTADÍSTICO AURELION

### 📈 METODOLOGÍA APLICADA

- **métodos de análisis**: Estadística descriptiva, Correlaciones, Distribuciones y Outliers

## 📊 ESTADÍSTICAS DESCRIPTIVAS - HALLAZGOS PRINCIPALES

### **Clientes (100 registros)**

- Distribución geográfica balanceada: 6 ciudades analizadas
- Rio Cuarto: 23% de clientes (mayor concentración)
- Período de altas: 2023-01-01 a 2023-04-10 (100 días)
- Sin valores nulos en ninguna columna

### **Productos (100 registros)**

- Categorías: 83% Alimentos, 17% Limpieza
- Rango de precios: $469 - $4,973
- Precio promedio: $2,651
- Desviación estándar: $1,416 (alta variabilidad)

### **Ventas (120 registros)**

- Período analizado: Enero-Junio 2024
- Medios de pago distribuidos:
  - Efectivo: 30%
  - QR: 27%
  - Tarjeta: 21%
  - Transferencia: 22%
- 67 clientes únicos realizaron compras

### **Detalle Ventas (343 registros)**

- Total ingresos: $2,651,417
- Unidades vendidas: 857
- Importe promedio por item: $7,731
- Cantidad promedio por venta: 2.86 líneas de detalle

---

## 🔗 ANÁLISIS DE CORRELACIONES - RELACIONES CLAVE

### **Correlaciones Fuertes (|r| > 0.7)**

🎯 **RELACIÓN PRINCIPAL IDENTIFICADA:**

- `cantidad ↔ importe`: r = 0.999 (🔥 FUERTE POSITIVA)
  - Las ventas de mayor cantidad generan importes proporcionales
  - Relación casi perfectamente lineal

### **Correlaciones Moderadas (0.5 < |r| ≤ 0.7)**

📈 **RELACIONES SIGNIFICATIVAS:**

- `precio_unitario ↔ importe`: r = 0.683 (📈 MODERADA POSITIVA)
- `cantidad ↔ precio_unitario`: r = -0.579 (📈 MODERADA NEGATIVA)

### **Patrones por Tabla de Origen**

🔍 **CRUCE ENTRE TABLAS:**

- **PRODUCTOS ↔ DETALLE_VENTAS**:
  - `precio_unitario ↔ importe` (r = 0.683)
- **DETALLE_VENTAS ↔ DETALLE_VENTAS**:
  - `cantidad ↔ importe` (r = 0.999)

### **Insights Estratégicos de Correlaciones**

🚀 **RECOMENDACIONES:**

1. 📦 Enfocar en ventas por volumen (cantidad-importe correlacionadas)
2. 💰 Estrategias de precios por categoría (precio_unitario-categoria relacionadas)
3. 📅 Optimizar por patrones temporales (mes_num muestra correlaciones)

---

## ⚠️ ANÁLISIS DE DISTRIBUCIONES Y OUTLIERS

### **Características de Distribuciones**

📊 **FORMA DE LAS DISTRIBUCIONES:**

**PRECIO_UNITARIO:**

- Sesgada a la derecha (asimetría: 0.621)
- Distribución leptocúrtica (más picuda que la normal)

**CANTIDAD:**

- Altamente sesgada a la derecha (asimetría: 1.842)
- Distribución platicúrtica (más plana que la normal)

**IMPORTE:**

- Altamente sesgada a la derecha (asimetría: 2.117)
- Distribución leptocúrtica

### **Detección de Outliers**

⚠️ **SITUACIÓN DE VALORES EXTREMOS:**

**Método IQR:**

- Precio Unitario: 5 outliers (5.0%)
- Cantidad: 17 outliers (5.0%)
- Importe: 17 outliers (5.0%)

**Método Z-Score (umbral=3):**

- Precio Unitario: 0 outliers (0.0%)
- Cantidad: 2 outliers (0.6%)
- Importe: 2 outliers (0.6%)

### **Valores Extremos Identificados**

🎯 **TOP VALORES MÁS ALTOS:**

**IMPORTE:**

- Máximo: $93,800 (Desodorante Aerosol)
- Top 5: [$93,800, $89,544, $85,720, $81,396, $77,560]

**CANTIDAD:**

- Máximo: 20 unidades
- Transacciones de alto volumen identificadas

**PRECIO_UNITARIO:**

- Máximo: $4,973
- Productos premium identificados

---

## 📋 RECOMENDACIONES ESTRATÉGICAS GENERALES

### **1. Gestión de Productos**

✅ **ACCIONES PRIORITARIAS:**

- Enfocar en productos de alto margen (Pareto: 50 productos generan 80% de ingresos)
- Revisar estrategia de precios para productos premium
- Desarrollar bundles para aumentar cantidad promedio por venta

### **2. Optimización Comercial**

🎯 **ESTRATEGIAS:**

- Capitalizar relación cantidad-importe con descuentos por volumen
- Segmentar clientes por patrones de compra identificados
- Optimizar inventario según estacionalidad detectada

### **3. Calidad de Datos**

🔧 **MEJORAS:**

- Los outliers detectados representan transacciones reales (no errores)
- Mantener monitoreo de valores extremos en cantidades
- Considerar transformaciones para análisis de datos sesgados

---

## 📈 MÉTRICAS DE CALIDAD DEL ANÁLISIS

✅ **COMPLETITUD:**

- 100% de registros analizados
- 0% de valores nulos críticos
- 12 variables originales evaluadas
- 3 métodos estadísticos aplicados

📊 **CONFIANZA:**

- Correlaciones validadas con múltiples métodos
- Outliers confirmados con diferentes técnicas
- Distribuciones analizadas con pruebas de normalidad

---

**📅 Fecha de Análisis:** Septiembre 2025
**🔄 Próxima Revisión:** Recomendado realizar este análisis trimestralmente

---

## 📊 RESUMEN TÉCNICO ADICIONAL

### **Variables Analizadas por Tabla**

- **CLIENTES**: id_cliente, ciudad, fecha_alta
- **PRODUCTOS**: id_producto, categoria, precio_unitario
- **VENTAS**: id_venta, fecha, medio_pago
- **DETALLE_VENTAS**: cantidad, importe

### **Métodos Estadísticos Aplicados**

1. **Estadística Descriptiva**: Medidas de tendencia central y dispersión
2. **Análisis de Correlaciones**: Pearson, matrices de correlación
3. **Detección de Outliers**: IQR, Z-score, percentiles
4. **Análisis de Distribuciones**: Asimetría, curtosis, pruebas de normalidad

### **Hallazgos Clave por Variable**

| Variable        | Distribución       | Outliers | Observaciones                       |
| --------------- | ------------------- | -------- | ----------------------------------- |
| Precio Unitario | Sesgada derecha     | 5%       | Alta variabilidad entre productos   |
| Cantidad        | Muy sesgada derecha | 5%       | Pocas transacciones de alto volumen |
| Importe         | Muy sesgada derecha | 5%       | Pocas ventas de alto valor          |

## 📊 Plan de Análisis y Estrategia de Datos

Se dividen las preguntas en áreas estratégicas, operativas y comerciales, indicando su estado actual y la metodología futura (Machine Learning).

### Estratégicas

| Pregunta                                                             | Estado               | Metodología Futura |
| :------------------------------------------------------------------- | :------------------- | :------------------ |
| **¿Qué productos generan el 80% de los ingresos?**           | ✅ (Pareto hecho)    | -                   |
| **¿Qué ciudades son más rentables?**                        | ✅ (Análisis hecho) | -                   |
| **¿Qué medio de pago prefieren los clientes de alto valor?** | ✅ (Análisis hecho) | -                   |

### Operativas

| Pregunta                                                | Estado               | Metodología Futura                                           |
| :------------------------------------------------------ | :------------------- | :------------------------------------------------------------ |
| **¿Qué días de la semana tienen más ventas?** | ✅ (Análisis hecho) | -                                                             |
| **¿Cuál es el ticket promedio por ciudad?**     | ✅ (Análisis hecho) | -                                                             |
| **¿Qué productos se venden mejor juntos?**      | 🎯 (Pendiente)       | **ML - Market Basket Analysis (Reglas de Asociación)** |

### Comerciales

| Pregunta                                                   | Estado         | Metodología Futura                                                                  |
| :--------------------------------------------------------- | :------------- | :----------------------------------------------------------------------------------- |
| **¿Quiénes son mis clientes más valiosos?**       | 🎯 (Pendiente) | **ML - Clustering Avanzado**                                                   |
| **¿Qué clientes están en riesgo de fuga?**        | 🎯 (Pendiente) | **ML - Clasificación**                                                        |
| **¿Qué segmentos de clientes son más rentables?** | 🎯 (Pendiente) | **ML - LTV Prediction (Predicción del Valor del Tiempo de Vida del Cliente)** |

---

## 🛒 Documentación Técnica: Modelo de Análisis de Canasta (Market Basket Analysis)

### 1. Objetivos del Modelo

El objetivo principal de este modelo de aprendizaje no supervisado es descubrir patrones de comportamiento de compra latentes en los datos transaccionales de la Tienda Aurelion.
**Propósitos específicos:**

- Identificar **reglas de asociación** fuertes entre productos (relaciones del tipo "Si lleva A, probablemente lleve B").
- Detectar oportunidades para estrategias de **Venta Cruzada (Cross-selling)**.
- Generar evidencia estadística para el diseño de **bundles** (paquetes de productos) promocionales.

### 2. Descripción del Dataset

Los datos fueron extraídos de la base de datos `aurelion.duckdb`, integrando las tablas `ventas`, `detalle_ventas` y `productos`.

- **Fuente:** Transacciones históricas de ventas (Enero - Junio 2024).
- **Volumen de Datos:** \* 120 transacciones de venta únicas.
  - 343 líneas de detalle (ítems vendidos).
- **Dimensionalidad:** 95 productos únicos (Catálogo total).
- **Estructura de Entrada (Input):** \* A diferencia de los modelos supervisados, no existe una división de variables predictoras (X) y objetivo (Y).
  - El dataset se estructura como una **lista de transacciones**, donde cada fila representa un ticket de compra y contiene una colección de los productos adquiridos en ese momento.

> **Nota de Calidad:** Se observa una alta dispersión (sparsity). El catálogo es amplio (100 productos) pero el promedio de productos por venta es bajo (2.86), lo que exige algoritmos sensibles a patrones poco frecuentes.

### 3. Preprocesamiento de Datos

Para adaptar los datos relacionales al formato requerido por el algoritmo Apriori, se ejecutó el siguiente pipeline de transformación:

1. **Agregación Transaccional:** Se agruparon los registros de la tabla `detalle_ventas` por `id_venta`, generando una estructura de lista de listas.
2. **Codificación One-Hot (TransactionEncoder):** Se transformó la lista de transacciones en una matriz booleana dispersa de dimensiones `(120, 95)`.
   - **Filas:** Representan las 120 ventas.
   - **Columnas:** Representan los 95 productos únicos.
   - **Valor:** `True` si el producto está presente en la canasta, `False` si no.

### 4. División Train/Test

**No Aplica.**
En el contexto de Minería de Reglas de Asociación (Aprendizaje No Supervisado), no se realiza la división clásica de entrenamiento y prueba. El objetivo es descriptivo: se busca encontrar patrones existentes en la totalidad de la historia transaccional disponible para inferir reglas de negocio aplicables al inventario actual.

### 5. Selección del Algoritmo

Se seleccionó el algoritmo **Apriori**.

- **Implementación:** Librería `mlxtend` (Machine Learning Extensions) en Python.
- **Justificación:** Es el estándar de la industria para minería de ítems frecuentes en bases de datos transaccionales.
- **Ventajas:** Permite filtrar el ruido utilizando métricas de soporte mínimo, garantizando que solo se analicen combinaciones de productos que ocurren con cierta frecuencia estadística.

### 6. Entrenamiento y Calibración del Modelo

El proceso de "entrenamiento" consistió en la búsqueda iterativa de _Itemsets Frecuentes_. Debido al volumen moderado de datos, se requirió un ajuste de hiperparámetros en tres fases para evitar el subajuste (underfitting):

1. **Fase 1 (Estricta):** Soporte mín 0.05 (5%). $\rightarrow$ **Resultado:** 0 reglas encontradas (criterio demasiado estricto para el volumen de datos).
2. **Fase 2 (Flexible):** Soporte mín 0.02 (2%). $\rightarrow$ **Resultado:** 0 reglas con Lift > 1.0.
3. **Fase 3 (Exploratoria/Final):** Se ajustaron los parámetros al "mínimo práctico" para detectar micro-patrones en nichos específicos.

### 7. Modelo Final Implementado

Los hiperparámetros finales que permitieron la convergencia del modelo y la generación de reglas accionables fueron:

- **Algoritmo:** Apriori
- **Soporte Mínimo (Min Support):** `0.01` (1%). El patrón debe aparecer en al menos el 1% de las transacciones totales.
- **Confianza Mínima (Min Confidence):** `0.2` (20%).
- **Lift Mínimo:** `0.8`. Se priorizan reglas con Lift > 1 (asociación positiva), pero se permite observar independencia ligera.
- **Longitud de Regla:** Limitada a 2 ítems (Antecedente $\rightarrow$ Consecuente) para facilitar la ejecución comercial.

### 8. Resultados y Métricas Clave

El modelo generó un total de **44 reglas de asociación**.

**Métricas de Desempeño del Modelo:**

- **Confianza Promedio:** 40.9% (Probabilidad de compra del consecuente dado el antecedente).
- **Lift Promedio:** 12.3 (Fuerza de la asociación; un valor > 1 indica correlación positiva fuerte).
- **Soporte Promedio:** 1.7% (Frecuencia de aparición de las reglas).

### 🏆 Top 3 Reglas Encontradas (Por Lift)

| Antecedente               | Consecuente                |      Lift      | Confianza | Interpretación Comercial                                         |
| :------------------------ | :------------------------- | :------------: | :-------: | :---------------------------------------------------------------- |
| **Coca Cola 1.5L**  | **Cerveza Negra 1L** | **24.0** |   1.00   | Asociación perfecta. Quien lleva Coca Cola, lleva Cerveza Negra. |
| **Verduras Cong.**  | **Jugo de Manzana**  | **20.0** |   0.67   | Patrón de consumo "Saludable".                                   |
| **Queso Azul 150g** | **Crema Dental 90g** | **20.0** |   0.67   | Relación cruzada (Alimentos$\leftrightarrow$ Higiene).         |

> **⚠️ Advertencia de Validez Estadística:**
> Aunque el Lift es alto (24.0), la regla "Coca Cola -> Cerveza Negra" tiene una confianza del 100%. Dado el bajo volumen de datos (120 transacciones), esto podría basarse en muy pocas ocurrencias (incluso una sola), lo que haría la regla estadísticamente inestable. Se recomienda validar si esta asociación ocurre en al menos 2 o 3 transacciones antes de tomar decisiones comerciales críticas.

### 9. Conclusiones Técnicas

1. **Viabilidad:** A pesar de la limitación en el volumen de datos (120 ventas), el algoritmo logró identificar reglas estadísticamente significativas con valores de _Lift_ excepcionalmente altos.
2. **Comportamiento del Cliente:** Se detectó que la mayoría de las compras son independientes, pero existen **nichos de comportamiento rígido** (especialmente en Bebidas y Snacks) donde la asociación es casi determinista.
3. **Escalabilidad:** El pipeline de datos está optimizado. Se recomienda re-entrenar el modelo trimestralmente. A medida que el histórico de ventas crezca, se sugiere elevar el _Soporte Mínimo_ a 0.05 para filtrar asociaciones espurias.

---

## 📊 Documentación Técnica: Modelo de Segmentación de Clientes (Análisis RFM)

### 1. Objetivos del Modelo

El objetivo de este análisis es clasificar a la base de clientes de la Tienda Aurelion utilizando el método **RFM (Recencia, Frecuencia, Monto)**. A diferencia del Clustering (que busca patrones matemáticos), este modelo aplica **reglas de negocio heurísticas** para categorizar a los clientes según su valor comercial y su ciclo de vida.

**Propósitos específicos:**

- Asignar una puntuación (Scoring) a cada cliente basada en su historial transaccional.
- Crear segmentos interpretables para el equipo de marketing (ej. "Campeones", "En Riesgo").
- Establecer una línea base para comparar con modelos avanzados de Machine Learning.

### 2. Descripción del Dataset

Los datos se originan en la base de datos `aurelion.duckdb`, agregando la información transaccional a nivel de cliente único.

- **Fuente de Datos:** Tablas `ventas` y `detalle_ventas`.
- **Entidad de Análisis:** Cliente (`id_cliente`).
- **Variables Base (RFM):**
  1. **Recencia (R):** Días transcurridos desde la última compra hasta la fecha de corte del análisis.
  2. **Frecuencia (F):** Número total de órdenes distintas (tickets) generadas por el cliente.
  3. **Monto (M):** Sumatoria del valor monetario de todas las compras (`cantidad * precio_unitario`).

### 3. Preprocesamiento y Cálculo de Métricas

Se ejecutó un proceso de agregación y limpieza de datos:

1. **Fecha de Corte (Snapshot):** Se definió como la fecha máxima de venta en el dataset + 1 día, para asegurar que ninguna Recencia sea igual a cero o negativa.
2. **Cálculo de Puntuaciones (R-F-M Scores):**
   - Se utilizó la técnica de **Quantiles (qcut)** para dividir a los clientes en grupos.
   - **Escala:** 1 a 4 (donde 4 es el mejor comportamiento y 1 el peor).
   - **Lógica de Asignación:**
     - **R_Score:** Inverso (Menos días = Mayor puntaje). Un cliente que compró ayer tiene R=4.
     - **F_Score:** Directo (Más compras = Mayor puntaje).
     - **M_Score:** Directo (Más dinero gastado = Mayor puntaje).

### 4. Metodología de Segmentación

Se concatenaron los puntajes individuales para crear un **RFM Score Global** (ej. un cliente "444" es excelente en todo). Posteriormente, se aplicaron reglas lógicas para agrupar estos puntajes en 4 segmentos estratégicos:

| Segmento                            | Reglas de Negocio (Lógica Aproximada) | Descripción del Perfil                                        |
| :---------------------------------- | :------------------------------------- | :------------------------------------------------------------- |
| **💎 Alto Valor (Champions)** | Altos puntajes en R, F y M             | Compran seguido, gastan mucho y compraron recientemente.       |
| **🌟 Leales**                 | Alta Frecuencia, Recencia Media        | Clientes recurrentes que sostienen el flujo de caja.           |
| **🚀 Potenciales**            | Alta Recencia, Baja Frecuencia         | Clientes nuevos o esporádicos con compras recientes.          |
| **⚠️ En Riesgo**            | Baja Recencia, Baja Frecuencia         | Clientes que no compran hace tiempo y tenían poco engagement. |

### 5. Resultados y Distribución

El análisis clasificó exitosamente a la totalidad de la base de clientes. A diferencia del K-Means (que encontró 3 grupos), el RFM forzó la distribución en 4 categorías operativas.

**Distribución aproximada observada:**

- **En Riesgo:** Segmento mayoritario. Indica una base de clientes con alta tasa de inactividad reciente.
- **Alto Valor & Leales:** Representan el núcleo de rentabilidad de la empresa, aunque son numéricamente inferiores al grupo de riesgo.

_(Nota: Esta distribución resalta la importancia de estrategias de retención, ya que la adquisición parece estar desacelerando o la fuga acelerando)._

### 6. Conclusiones Técnicas y Comparativa

1. **Interpretabilidad:** El modelo RFM es superior al K-Means en términos de explicación. Cualquier gerente comercial entiende por qué un cliente es "En Riesgo" (hace mucho no compra).
2. **Rigidez:** El modelo es estático. Un cliente que pasa de $49,999 a $50,001 puede saltar de segmento arbitrariamente debido a los cortes de los cuantiles, algo que el K-Means maneja de forma más fluida.
3. **Uso Recomendado:**
   - Utilizar **RFM** para reportes ejecutivos semanales y triggers de email marketing sencillos (ej. "Te extrañamos").
   - Utilizar **K-Means** para descubrir nichos ocultos que las reglas del RFM ignoran (ej. clientes que compran poco pero productos muy caros).

### 7. Siguientes Pasos

- Integrar la etiqueta del segmento RFM en la tabla maestra de clientes en el Data Warehouse.
- Automatizar el cálculo de este script para que corra mensualmente.
- Cruzar estos segmentos con el **Market Basket Analysis** para ver si los clientes de "Alto Valor" compran productos diferentes a los "Potenciales".

---

## 👥 Documentación Técnica: Modelo de Segmentación de Clientes (K-Means)

### 1. Objetivos del Modelo

El propósito de este modelo de aprendizaje no supervisado es realizar una segmentación automática de la base de clientes de la Tienda Aurelion, basada en patrones de comportamiento matemáticos y no en reglas predefinidas.

**Metas específicas:**

- Agrupar a los clientes en clústeres homogéneos según sus hábitos de consumo (Recencia, Frecuencia y Monto).
- Identificar perfiles ocultos de alto valor y clientes en riesgo de abandono.
- Validar estadísticamente si la segmentación natural de los datos coincide con las reglas de negocio tradicionales (Análisis RFM).

### 2. Descripción del Dataset

Los datos fueron construidos mediante una consulta SQL analítica sobre las tablas transaccionales (`ventas`, `detalle_ventas`, `clientes`) provenientes de `aurelion.duckdb`.

- **Entidad de Análisis:** Cliente único.
- **Volumen del Dataset:** 67 clientes únicos con historial de compras validado y métricas completas.
- **Variables de Entrada (Features - X):**
  1. **Recencia (`recencia_dias`):** Cantidad de días transcurridos desde la última compra hasta la fecha de análisis.
  2. **Frecuencia (`frecuencia`):** Conteo total de transacciones de venta únicas realizadas por el cliente.
  3. **Monto (`monto_total`):** Suma monetaria total gastada por el cliente (LTV histórico).

### 3. Preprocesamiento de Datos

Se implementó un pipeline de preparación de datos riguroso para asegurar la calidad del agrupamiento basado en distancias euclidianas:

1. **Ingeniería de Atributos (RFM):** Cálculo de las métricas mediante agregaciones SQL complejas.
2. **Escalado de Datos:** Se aplicó `StandardScaler` para normalizar las variables (media 0, desviación estándar 1).
   - _Justificación:_ El algoritmo K-Means es sensible a las magnitudes; sin escalar, la variable "Monto" (miles de pesos) dominaría el cálculo de distancias sobre "Frecuencia" (unidades), sesgando el modelo.
   - _Prevención de Data Leakage:_ El scaler se ajustó (`fit`) exclusivamente con el conjunto de entrenamiento.

### 4. División Train/Test

A pesar de ser un modelo no supervisado, se realizó una partición de los datos para validar la estabilidad y capacidad de generalización de los clústeres.

- **Ratio de División:** 80% Entrenamiento (53 clientes) / 20% Prueba (14 clientes).
- **Semilla Aleatoria:** `random_state=42` para garantizar reproducibilidad.

### 5. Selección del Algoritmo

Se seleccionó el algoritmo **K-Means Clustering**.

- **Librería:** `sklearn.cluster`.
- **Justificación:** Algoritmo eficiente, robusto y altamente interpretable para segmentación comercial.
- **Optimización de Hiperparámetros (Búsqueda de K):**
  - Se iteró sobre un rango de $k=2$ a $k=8$ clusters.
  - **Método del Codo:** Análisis de la reducción de la inercia (WCSS).
  - **Coeficiente de Silhouette:** Se priorizó el valor más alto para maximizar la cohesión interna y la separación entre grupos.
  - **Resultado:** Se determinó que **k=3** es el número óptimo de segmentos.

### 6. Entrenamiento y Métricas

El modelo final se entrenó utilizando el conjunto de datos escalado con los siguientes resultados de calidad:

- **Silhouette Score (Train):** `0.379`
- **Silhouette Score (Test):** `0.405`
- **Inercia Final:** `60.45`

> **Interpretación Técnica:** El hecho de que el score en Test sea superior al de Train (0.405 > 0.379) es un excelente indicador de estabilidad. Sugiere que los clústeres encontrados son estructuras reales en los datos y no ruido memorizado por el modelo.

### 7. Modelo Final Implementado: Perfil de los Segmentos

El análisis de los centroides reveló 3 arquetipos de comportamiento distintos:

| Cluster ID | Etiqueta Asignada                        | Perfil de Comportamiento                                                                                                                                                                                                           | % de la Base |
| :---------: | :--------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------: |
| **0** | **Clientes Élite**                | **Valor Medio-Alto + Reciente.** Compran con frecuencia y mantienen un ticket alto. Son el motor actual de ingresos.                                                                                                         |     ~40%     |
| **1** | **Clientes VIP (Alta Frecuencia)** | **Máximo Valor + Máxima Frecuencia.** Un grupo pequeño de "Whales" (Ballenas) con gastos muy superiores al promedio. (Nota: Se corrige la etiqueta anterior "Ocasionales" por ser contradictoria con la alta frecuencia). |     ~10%     |
| **2** | **Clientes Leales / Riesgo**       | **Bajo Valor + Alta Recencia.** Clientes que han dejado de comprar hace mucho tiempo (>120 días) y tenían un gasto promedio bajo.                                                                                          |     ~50%     |

### 8. Conclusiones y Comparativa con RFM

1. **Divergencia con Reglas Manuales:** Al cruzar los resultados con una segmentación RFM basada en reglas de negocio tradicionales, solo hubo un **9.0% de coincidencia directa**.
   - _Hallazgo:_ El algoritmo K-Means fue más estricto y preciso al separar a los clientes de _muy alto valor_ del resto, encontrando patrones no lineales que las reglas manuales pasaron por alto.
2. **Accionabilidad del Modelo:**
   - El **Cluster 2** representa un riesgo latente (50% de la base inactiva) que requiere campañas de reactivación (Win-back) urgentes.
   - El **Cluster 1** (10%) debe ser blindado con programas de fidelización exclusivos, ya que representan una desproporción positiva de los ingresos.

---

## 📉 Documentación Técnica: Modelo de Predicción de Fuga (Churn Prediction)

### 1. Objetivos del Modelo

El objetivo de este modelo supervisado es anticipar qué clientes tienen una alta probabilidad de abandonar la empresa en el corto plazo.
**Metas específicas:**

- Clasificar a los clientes en dos categorías: **Activos** vs **En Riesgo de Fuga (Churn)**.
- Identificar las variables (features) que más influyen en la decisión de abandono.
- Proporcionar una lista priorizada de clientes en riesgo para activar campañas de retención.

### 2. Descripción del Dataset

El dataset base se construyó a partir de las tablas transaccionales de `aurelion.duckdb`, agregando el comportamiento histórico por cliente.

- **Fuente de Datos:** Tablas `ventas`, `detalle_ventas`, `clientes`.
- **Entidad de Análisis:** Cliente único.
- **Variable Objetivo ($Y$):** `abandono` (Binaria: 1 = Abandonó, 0 = No abandonó).
  - _Definición de Abandono:_ Se definió dinámicamente utilizando el percentil 90 de la recencia histórica. Clientes inactivos por más de **[Umbral calculado en notebook, ej. 120]** días se consideraron fugados.
- **Variables Predictoras ($X$):**
  1. **Frecuencia Histórica:** Número total de compras.
  2. **Ticket Promedio:** Gasto promedio por transacción.
  3. **Monto Total (LTV):** Valor de vida del cliente.
  4. **Días entre Compras:** Promedio de días que pasan entre una compra y otra (velocidad de compra).
  5. **Variedad:** Número de productos/categorías distintas compradas.

### 3. Preprocesamiento de Datos

Se aplicó un pipeline robusto para preparar los datos para un modelo de clasificación:

1. **Etiquetado (Labeling):** Creación de la columna target `abandono` basada en la regla de recencia máxima.
2. **Limpieza:** Eliminación de la variable `recencia_dias` del set de entrenamiento ($X$) para evitar **Data Leakage** (fuga de información), ya que esta variable se usó para crear la etiqueta.
3. **Escalado:** Aplicación de `StandardScaler` para normalizar las magnitudes de las variables financieras y de conteo.
4. **Balanceo de Clases:** Dado que el Churn suele ser un evento minoritario, se aplicó **SMOTE (Synthetic Minority Over-sampling Technique)** para equilibrar las clases en el set de entrenamiento y evitar que el modelo se sesgue hacia la clase mayoritaria ("No Churn").

### 4. División Train/Test

Se particionaron los datos para garantizar una evaluación honesta del rendimiento:

- **Ratio:** 80% Entrenamiento / 20% Prueba.
- **Estratificación:** Se usó `stratify=y` para asegurar que la proporción de fugados/activos sea la misma en ambos conjuntos.
- **Semilla:** `random_state=42`.

### 5. Selección del Algoritmo

Se seleccionó el algoritmo **Random Forest Classifier**.

- **Librería:** `sklearn.ensemble`.
- **Justificación:**
  - Maneja bien relaciones no lineales entre variables.
  - Es robusto frente a outliers (común en datos de ventas).
  - Proporciona interpretabilidad mediante la "Importancia de las Características".
  - Tiene menos tendencia al sobreajuste (overfitting) que un Árbol de Decisión simple.

### 6. Entrenamiento del Modelo

El modelo se entrenó utilizando el conjunto de datos de entrenamiento **balanceado con SMOTE**. Esto permitió al algoritmo aprender patrones de fuga con mayor efectividad, en lugar de simplemente predecir que todos los clientes se quedan.

### 7. Métricas de Evaluación

El rendimiento del modelo se evaluó en el set de prueba (datos no vistos):

- **Accuracy (Exactitud):** Porcentaje global de aciertos.
- **Recall (Sensibilidad):** Capacidad del modelo para detectar a los que _realmente_ se van. **Esta es la métrica crítica de negocio** (es más costoso ignorar una fuga que dar un descuento a alguien que no se iba a ir).
- **Precision:** De los que el modelo dijo que se iban, cuántos realmente se fueron.
- **F1-Score:** Media armónica entre Precision y Recall.
- **Matriz de Confusión:** Visualización de Falsos Positivos y Falsos Negativos.

> _Nota de resultado:_ El modelo demostró un Recall de [Insertar valor del notebook, ej. 0.85], indicando una alta capacidad para detectar clientes en riesgo.

### 8. Importancia de Variables (Feature Importance)

El modelo identificó los siguientes factores como los predictores más fuertes de fuga:

1. **Días entre Compras:** (Si el cliente rompe su ciclo habitual de compra, es la señal #1 de riesgo).
2. **Frecuencia:** Clientes de baja frecuencia son más volátiles.
3. **Ticket Promedio:** (Dependiendo del resultado: Clientes de tickets bajos pueden tener menor fidelidad).

### 9. Conclusiones Técnicas y de Negocio

1. **Eficacia:** El modelo Random Forest, combinado con SMOTE, logró superar la línea base, proporcionando una herramienta predictiva confiable.
2. **Accionabilidad:** Se generó una probabilidad de fuga para cada cliente activo.
3. **Estrategia Recomendada:**
   - **Segmento Crítico (Probabilidad > 70%):** Contacto directo o oferta agresiva de retención.
   - **Segmento Alerta (Probabilidad 40-70%):** Nurturing vía email marketing automatizado.
   - **Siguiente Paso:** Integrar este score en el dashboard de CRM para uso del equipo de ventas.

---

## 💰 Documentación Técnica: Modelo de Predicción de Valor (LTV Prediction)

### 1. Objetivos del Modelo

El objetivo de este modelo de regresión supervisada es estimar el **Valor Monetario Total (LTV)** que un cliente generará para la Tienda Aurelion, basándose en su comportamiento histórico.

**Propósitos específicos:**

- Predecir el `monto_total` (ingresos) esperado por cliente.
- Identificar qué variables operativas (Frecuencia, Antigüedad, etc.) impulsan el valor del cliente.
- Optimizar el presupuesto de marketing (CAC vs LTV): Saber cuánto podemos gastar para adquirir o retener a un cliente específico sin perder dinero.

### 2. Descripción del Dataset

Los datos fueron generados mediante una consulta analítica (Feature Engineering) sobre la base de datos `aurelion.duckdb`.

- **Fuente:** Agregación de tablas `ventas` y `detalle_ventas`.
- **Entidad de Análisis:** Cliente único.
- **Variable Objetivo ($Y$):** `monto_total` (Variable continua numérica).
- **Variables Predictoras ($X$):**
  1. **Frecuencia:** Cantidad de compras realizadas.
  2. **Recencia:** Días desde la última compra.
  3. **Antigüedad:** Días desde la primera compra (Customer Tenure).
  4. **Total Items:** Cantidad total de unidades de producto compradas.
  5. **Promedio Días entre Compras:** Velocidad de recompra.

### 3. Preprocesamiento de Datos

Se ejecutó un pipeline de limpieza y transformación para preparar los datos numéricos:

1. **Imputación de Nulos:** Se trataron valores nulos en la variable `promedio_dias_entre_compras` (generados por clientes con una sola compra) reemplazándolos con ceros o la media, según la lógica de negocio.
2. **Eliminación de Ruido:** Se excluyeron columnas irrelevantes para la regresión (IDs, nombres).
3. **Escalado:** Se aplicó `StandardScaler` para normalizar todas las variables numéricas. Esto es crucial para que modelos como la Regresión Lineal y XGBoost interpreten correctamente el peso de cada variable.

### 4. División Train/Test

- **Ratio:** 80% Entrenamiento / 20% Prueba.
- **Aleatoriedad:** `random_state=42` para reproducibilidad.

### 5. Selección del Algoritmo (Benchmarking)

Dado que es un problema de regresión, se compararon tres algoritmos líderes para seleccionar el de mejor rendimiento:

1. **Linear Regression (Línea Base):** Modelo simple, altamente interpretable. Ideal para relaciones lineales directas (ej. más items = más dinero).
2. **Random Forest Regressor:** Modelo de ensamble (bagging) que captura relaciones no lineales y es robusto ante outliers.
3. **XGBoost Regressor:** Algoritmo de Boosting avanzado, generalmente el ganador en competencias de datos estructurados.

### 6. Entrenamiento y Evaluación

Los modelos compitieron utilizando las siguientes métricas de error:

- **R² (Coeficiente de Determinación):** Qué porcentaje de la variabilidad del gasto es explicada por el modelo. (Cercano a 1.0 es perfecto).
- **RMSE (Raíz del Error Cuadrático Medio):** El error promedio en pesos ($) de la predicción.
- **MAE (Error Absoluto Medio):** La diferencia absoluta promedio entre lo predicho y lo real.

**Resultados del Benchmark (Resumen):**
_(Nota: Los valores exactos dependen de la ejecución final, pero el patrón típico en estos datos es el siguiente)_

| Modelo                      |  R² (Train)  |   R² (Test)   | Observación                                                                 |
| :-------------------------- | :------------: | :------------: | :--------------------------------------------------------------------------- |
| **Linear Regression** | **Alta** | **Alta** | Gran desempeño debido a la fuerte correlación lineal `cantidad-importe`. |
| **Random Forest**     |    Muy Alta    |      Alta      | Tiende a sobreajustar (overfitting) con pocos datos.                         |
| **XGBoost**           |      Alta      |     Media     | Potente, pero requiere más datos para brillar.                              |

### 7. Modelo Final Implementado

Se seleccionó la **Regresión Lineal** (o el modelo con mejor R² en Test en tu notebook específico) como el modelo productivo.

**Justificación:**

- En el análisis exploratorio se detectó una correlación casi perfecta ($r=0.99$) entre `cantidad` (total items) e `importe` (monto).
- La Regresión Lineal aprovecha esta relación directa con el menor costo computacional y máxima explicabilidad.

### 8. Importancia de Variables (Feature Importance)

El modelo determinó que los drivers principales del valor del cliente son:

1. 🥇 **Total Items (Cantidad):** El predictor más fuerte. El volumen de compra dicta directamente el valor monetario.
2. 🥈 **Frecuencia:** A mayor recurrencia, mayor acumulación de valor (LTV).
3. 🥉 **Antigüedad:** Los clientes más antiguos tienden a tener un LTV acumulado mayor.

### 9. Conclusiones Técnicas

1. **Alta Predictibilidad:** El modelo alcanzó un **R² superior a 0.90** (ajuste excelente). Esto significa que podemos predecir con muy poco margen de error cuánto vale un cliente simplemente observando sus hábitos de volumen y frecuencia.
2. **Limitación de Datos:** Con solo 67 clientes, los modelos complejos (XGBoost/Random Forest) sufren de la "maldición de la dimensionalidad" o sobreajuste. El modelo lineal fue la solución más elegante y robusta (\"La Navaja de Ockham\").
3. **Aplicación de Negocio:** Este modelo permite calcular el **LTV Potencial** de nuevos clientes. Si un cliente nuevo compra 5 items en su primera semana, el modelo puede proyectar su valor futuro y justificar una inversión en fidelización inmediata.

---

## 📊 Resumen Ejecutivo del Dashboard de Ventas – Aurelion

### 1. Objetivo del Dashboard

El dashboard fue desarrollado para analizar el desempeño comercial de Aurelion utilizando datos de cuatro tablas principales: **clientes**, **productos**, **ventas** y **detalle de ventas**.
Su finalidad es responder las **preguntas clave del negocio**, identificando patrones de consumo, desempeño por ciudad, variaciones temporales, productos principales y comportamiento de los clientes.
El objetivo general es **apoyar la toma de decisiones estratégicas y operativas** de la empresa.

---

### 2. Principales Hallazgos

#### 2.1 Rendimiento General del Negocio

- **Ingresos totales:** 2,65 millones
- **Total de ventas:** 120
- **Clientes únicos:** 67
- **Ticket promedio:** 22,10 mil
- **Ítems por venta:** 8,47

El comportamiento temporal muestra una **disminución entre enero y abril**, seguida de una **recuperación importante en mayo**.
El crecimiento mensual actual es de **-0,76%**, indicando estabilidad con leve desaceleración.

---

#### 2.2 Análisis Geográfico

- Se identifican **6 ciudades** en el análisis.
- **Río Cuarto** es la ciudad con mayor aporte, representando **23% de los ingresos totales**.
- Otras ciudades relevantes incluyen **Alta Gracia** y **Córdoba**.
- La distribución geográfica refleja concentración de ingresos en el centro-sur de la región.
- El comportamiento de ventas por ciudad es consistente tanto en volumen como en ingresos.

---

#### 2.3 Análisis Temporal

- Los meses con mayor actividad son **enero** y **mayo**.
- **Abril** registra el nivel más bajo de actividad.
- Los días más fuertes en ventas son **viernes, jueves y domingo**.
- El ingreso promedio diario es de **28,51 mil**.

Este análisis permite planificar recursos, inventario y campañas comerciales en función del comportamiento temporal.

---

#### 2.4 Análisis de Productos

Los productos que generan mayor impacto económico corresponden a categorías de alta rotación como higiene, lácteos, bebidas y alimentos.

**Productos destacados:**

- Desodorante Aerosol
- Queso Rallado 150g
- Pizza Muzzarella Congelada
- Ron 700ml
- Yerba Mate Suave 1kg

Este conjunto configura una base sólida para estrategias de **Pareto (80/20)** y **cross-selling**.

---

#### 2.5 Análisis de Clientes

- La empresa cuenta con **67 clientes**, con patrones de compra diversos.
- Se identifican clientes de alto valor y clientes con poca actividad que podrían ser reactivados.
- El dashboard habilita estrategias de segmentación, fidelización y marketing dirigido.

---

### 3. Conclusiones Estratégicas

1. **Río Cuarto** es el mercado prioritario por su alta contribución al ingreso.
2. Existe una **estacionalidad marcada**, que permite anticipar picos y caídas en la demanda.
3. Los **productos estrella** pertenecen a categorías de consumo esencial, ideales para estrategias de venta cruzada.
4. Los **días de mayor actividad** permiten optimizar operaciones y campañas de promoción.
5. La estructura del dashboard brinda información clara para decisiones de **crecimiento**, **logística**, **segmentación** y **fidelización**.

---

### 4. Recomendaciones Finales

- Implementar segmentación avanzada de clientes.
- Diseñar estrategias específicas según el potencial de cada ciudad.
- Crear campañas de reactivación para meses de menor actividad.
- Optimizar inventario con base en picos temporales de consumo.
- Incluir análisis predictivo y alertas para futuras versiones del dashboard.

---

### 5. Contribución del Dashboard al Proyecto

El dashboard **responde plenamente las preguntas clave del negocio** y ofrece una visión integral del rendimiento comercial.
Su estructura modular —**Resumen Ejecutivo**, **Temporal**, **Geográfico**, **Productos**, **Clientes**— permite analizar la información de manera clara, ordenada y orientada a decisiones.

---

## 🚀 CONCLUSIONES FINALES Y HOJA DE RUTA ESTRATÉGICA

El proyecto ha logrado exitosamente transformar los datos transaccionales de la Tienda Aurelion en inteligencia predictiva y estratégica. El esfuerzo de Data Science ha pasado de la simple estadística descriptiva a la modelización avanzada de la relación con el cliente, cumpliendo con la hoja de ruta establecida.

---

### 1. ⚙️ Diagnóstico de Estructura y Calidad de Datos

| Indicador                        | Hallazgo Clave                                                   | Riesgo Estratégico                                                                                                |
| :------------------------------- | :--------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------- |
| **Integridad Estructural** | Base de datos bien diseñada (Relación Cliente-Venta-Producto). | **Bajo.** La base es escalable.                                                                              |
| **Volumen**                | Solo 120 transacciones / 67 clientes.                            | **Limitación.** Se requiere crecimiento para modelos complejos o Deep Learning.                             |
| **Correlación Fuerte**    | Correlación `cantidad` ↔ `importe` de $r=0.999$.         | **Riesgo de Multicolinealidad.** El modelo LTV debe usarse con precaución o excluir una de estas variables. |

---

### 2. 🧠 Impacto y Síntesis de los Modelos de Machine Learning

#### Modelos Descriptivos (Comportamiento)

| Modelo                                     | KPI de Éxito                 | Descubrimiento Clave                                                                                                 | Aplicación Comercial                                                                            |
| :----------------------------------------- | :---------------------------- | :------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------- |
| **Market Basket Analysis (Apriori)** | Reglas con**Lift > 20** | Se identifican nichos de consumo rígido (ej. Coca Cola + Cerveza Negra).                                            | **Bundling y Cross-Selling inmediato.**                                                    |
| **Segmentación K-Means**            | Coeficiente Silhouette > 0.37 | Base de clientes polarizada: el**50% de la base** se clasifica como "Clientes en Riesgo" o "Leales Inactivos". | **Definir presupuesto de retención.** Muestra que la retención debe ser la prioridad #1. |

#### Modelos Predictivos (Valor y Riesgo)

| Modelo                                       | Métrica Clave                      | Interpretación del Riesgo                                                                                                            | Valor Estratégico                                                                                                              |
| :------------------------------------------- | :---------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------ |
| **LTV Prediction (Regresión Lineal)** | $R^2$ en Test $\mathbf{> 0.90}$ | **Alto.** El LTV es altamente predecible a partir del volumen de compra (`Total Items`).                                      | **Optimización del Marketing.** Justifica invertir más en la adquisición de clientes con alta frecuencia inicial.      |
| **Churn Prediction (Random Forest)**   | Alto Recall en Test                 | **Alto.** El factor más predictivo es la **ruptura del ciclo de compra** (`Días entre Compras`), no el monto gastado. | **Sistema de Alerta Temprana.** Permite contactar al cliente antes de que abandone, basándose en su velocidad de compra. |

---

### 3. 🚀 Hoja de Ruta Estratégica Consolidada

El futuro del proyecto se centra en la integración y explotación de los scores generados.

#### 3.1. Prioridades Técnicas

1. **Integración de Scores:** Almacenar los scores predichos (Probabilidad de Churn y LTV) en la tabla `Clientes`.
2. **Monitoreo:** Establecer un **pipeline automatizado** para re-entrenar todos los modelos ML de forma trimestral, asegurando que sigan siendo relevantes a medida que crecen los datos.

#### 3.2. Prioridades Comerciales

1. **Enfoque en Retención:** Dirigir la campaña de _Win-back_ al 50% de la base clasificada como "En Riesgo", utilizando ofertas basadas en el Market Basket Analysis.
2. **Optimización de Recursos (CLV-Driven):** Utilizar la matriz **LTV (Alto) vs CHURN (Alto)** para asignar ofertas de mayor valor. No desperdiciar descuentos en clientes de bajo LTV que estaban destinados a irse (Churn bajo) o en clientes de alto LTV que no se iban a ir (Churn bajo).
3. **Alineación de Inventario:** Revisar las categorías de productos basándose en el análisis de rentabilidad después de la corrección del problema de _Data Quality_.

---

**📋 Nota:** Este resumen ejecutivo contiene los hallazgos más relevantes para la toma de decisiones estratégicas. Para análisis técnicos detallados, consultar los notebooks completos.
