# 🛒 Visor de Documentación - Tienda Aurelion

[![Python Version](https://img.shields.io/badge/python-3.7%2B-blue)](https://www.python.org/downloads/)
![Status](https://img.shields.io/badge/status-activo-success)
![License](https://img.shields.io/badge/license-MIT-green)


## 📖 ¿Qué es este proyecto?

**Visor Aurelion** es un programa de consola (línea de comandos) que te permite navegar y leer de forma interactiva la documentación técnica de una base de datos llamada "Tienda Aurelion". 

En lugar de abrir un archivo Markdown largo y perderte entre secciones, este visor te muestra un menú organizado donde puedes seleccionar qué parte quieres leer, ¡como si fuera un libro digital en tu terminal!

---

## 🎯 ¿Qué necesito para usar este proyecto?

### Requisitos Previos

1. **Python 3.7 o superior** instalado en tu computadora
2. Un editor de texto o IDE (recomendado: VS Code, PyCharm, o el Bloc de notas)
3. Una terminal o línea de comandos (CMD en Windows, Terminal en Mac/Linux)
4. Los archivos del proyecto descargados en tu computadora

### ¿Cómo sé si tengo Python instalado?

Abre tu terminal y escribe:

```bash
python --version
```

O en algunos sistemas:

```bash
python3 --version
```

**Deberías ver algo como:** `Python 3.11.4` (o cualquier versión 3.7 o mayor)

❌ **Si ves un error**, necesitas instalar Python primero:
- **Windows/Mac**: Descárgalo desde [python.org](https://www.python.org/downloads/)
- **Linux**: Ejecuta `sudo apt install python3` (Ubuntu/Debian)

---

## 📥 Paso 1: Descargar el Proyecto

### Descarga desde Google Drive

Este proyecto está alojado en Google Drive. Sigue estos pasos para descargarlo:

1. **Haz clic en este enlace:** [📂 Descargar Visor Aurelion desde Google Drive](https://drive.google.com/drive/folders/1Ya8bjm1Z1f7EiJ9IwQEo7q40j0DhmVyn?usp=drive_link)
2. Verás una carpeta con todos los archivos del proyecto
3. Haz clic derecho sobre la carpeta **"visor-aurelion"** (o el nombre que tenga)
4. Selecciona **"Descargar"** en el menú
5. Google Drive comprimirá automáticamente la carpeta en un archivo ZIP
6. Espera a que se complete la descarga (aparecerá en la carpeta de Descargas de tu navegador)

### Descomprimir el Archivo

Una vez descargado el archivo ZIP:

**En Windows:**
1. Ve a tu carpeta de **Descargas**
2. Busca el archivo `visor-aurelion.zip` (o similar)
3. Haz clic derecho sobre el archivo
4. Selecciona **"Extraer todo..."** o **"Extraer aquí"**
5. Elige una ubicación fácil de recordar (por ejemplo: `C:\Users\TuNombre\Proyectos\`)

**En Mac:**
1. Ve a tu carpeta de **Descargas**
2. Haz doble clic en el archivo `.zip`
3. Se extraerá automáticamente en la misma carpeta
4. Puedes mover la carpeta extraída a donde prefieras

**En Linux:**
1. Abre la terminal
2. Navega a Descargas: `cd ~/Descargas`
3. Extrae el archivo: `unzip visor-aurelion.zip`
4. O usa el gestor de archivos para extraer gráficamente

### Navegar a la Carpeta del Proyecto

Ahora necesitas abrir tu terminal y navegar a la carpeta que acabas de extraer:

```bash
cd ruta/a/tu/carpeta/visor-aurelion
```

**💡 Consejo para principiantes:** En Windows, puedes escribir `cd ` (con espacio) en la terminal y luego arrastrar la carpeta del proyecto a la ventana. ¡Automáticamente se escribirá la ruta completa!

**Ejemplo en Windows:**
```bash
cd C:\Users\TuNombre\Proyectos\visor-aurelion
```

**Ejemplo en Mac/Linux:**
```bash
cd /Users/TuNombre/Proyectos/visor-aurelion
```

---

## 📂 Paso 2: Verificar los Archivos

Dentro de la carpeta del proyecto deberías tener estos archivos:

```
visor-aurelion/
├── 📄 DOCUMENTACION.md      (Documentación de la base de datos)
├── 🐍 visor_aurelion.py     (Programa principal)
├── 📋 instrucciones.md      (Guía de mejoras - opcional)
├── 🖼️ diagrama.png           (Diagrama de flujo - opcional)
└── 📖 README.md             (Este archivo que estás leyendo)
```

**✅ Importante:** Los archivos `DOCUMENTACION.md` y `visor_aurelion.py` **DEBEN** estar en la misma carpeta.

---

## ▶️ Paso 3: Ejecutar el Programa

Tienes **dos opciones** para ejecutar el programa. Elige la que prefieras:

---

### Opción A: Desde la Terminal/CMD del Sistema (Tradicional)

#### Para Windows:

1. Abre la **Línea de comandos** (CMD) o **PowerShell**
2. Navega a la carpeta del proyecto (usa el `cd` que aprendiste arriba)
3. Ejecuta:

```bash
python visor_aurelion.py
```

O si lo anterior no funciona:

```bash
python3 visor_aurelion.py
```

#### Para Mac/Linux:

1. Abre la **Terminal**
2. Navega a la carpeta del proyecto
3. Ejecuta:

```bash
python3 visor_aurelion.py
```

---

### Opción B: Desde Visual Studio Code (Recomendado para Principiantes) ⭐

Si tienes **VS Code** instalado, esta opción es más visual y fácil:

#### Paso 1: Abrir el Proyecto en VS Code

**Método 1 - Desde VS Code:**
1. Abre **Visual Studio Code**
2. Ve a `File` → `Open Folder` (o `Archivo` → `Abrir carpeta`)
3. Selecciona la carpeta del proyecto `visor-aurelion`
4. Haz clic en **"Select Folder"** o **"Seleccionar carpeta"**

**Método 2 - Desde el Explorador de Archivos:**
1. Ve a la carpeta del proyecto en tu explorador de archivos
2. Haz **clic derecho** dentro de la carpeta
3. Selecciona **"Open with Code"** o **"Abrir con Code"**

#### Paso 2: Abrir la Terminal Integrada de VS Code

Una vez que el proyecto esté abierto en VS Code:

1. Ve al menú superior: `Terminal` → `New Terminal` (o `Terminal` → `Nueva terminal`)
2. O usa el atajo de teclado:
   - **Windows/Linux:** `Ctrl + Ñ` o `Ctrl + '`
   - **Mac:** `Cmd + Ñ` o `Cmd + '`

Se abrirá una terminal en la parte inferior de VS Code, **ya posicionada en la carpeta del proyecto**.

#### Paso 3: Ejecutar el Programa

En la terminal integrada de VS Code, escribe:

```bash
python visor_aurelion.py
```

O si no funciona:

```bash
python3 visor_aurelion.py
```

#### 💡 Ventajas de usar VS Code:

✅ **No necesitas navegar** con comandos `cd` - VS Code ya está en la carpeta correcta  
✅ **Puedes ver el código** mientras ejecutas el programa  
✅ **Terminal integrada** - Todo en una sola ventana  
✅ **Más fácil para debugging** si encuentras errores  
✅ **Autocompletado** y sugerencias de comandos

#### 🎓 Bonus: Ejecutar con un Solo Clic (Opcional)

Si quieres ejecutar el programa aún más fácil en VS Code:

1. Abre el archivo `visor_aurelion.py` en VS Code
2. Busca el **botón de Play ▶️** en la esquina superior derecha
3. Haz clic en él - el programa se ejecutará automáticamente en la terminal integrada

**Nota:** Para esto necesitas tener la extensión **"Python"** de Microsoft instalada en VS Code (VS Code te la sugerirá automáticamente cuando abras un archivo .py)

---

### ¿Cuál Opción Elegir?

| Situación | Opción Recomendada |
|-----------|-------------------|
| Soy principiante en programación | ⭐ **Opción B (VS Code)** |
| Ya tengo VS Code instalado | ⭐ **Opción B (VS Code)** |
| Prefiero lo simple y rápido | **Opción A (Terminal)** |
| No tengo VS Code y no quiero instalarlo | **Opción A (Terminal)** |
| Quiero aprender más sobre desarrollo | ⭐ **Opción B (VS Code)** |

---

## 🎮 Paso 4: Usar el Visor (Guía Interactiva)

Una vez que ejecutes el programa, verás algo como esto:

```
🔍 Iniciando Visor de Documentación - Tienda Aurelion...
📖 Cargando: DOCUMENTACION.md
✅ Se cargaron 7 secciones de la base de datos

══════════════════════════════════════════════════════════════════════
           RESUMEN EJECUTIVO - BASE DE DATOS AURELION
══════════════════════════════════════════════════════════════════════
📊 Total de secciones disponibles: 7
🛒 Clientes registrados: 95
📦 Productos en catálogo: 100
💰 Transacciones de venta: 120
📋 Líneas de detalle: 343
🌎 Cobertura: 6 ciudades de Córdoba, Argentina
══════════════════════════════════════════════════════════════════════

======================================================================
           🛒 VISOR DE DOCUMENTACIÓN - TIENDA AURELION
======================================================================
🔒 Secciones disponibles:
--------------------------------------------------
   1. 🗄️ ESTRUCTURA DE LA BASE DE DATOS
   2. 📊 DETALLE ESTRUCTURAL POR TABLA
   3. 📈 ESCALA Y VOLUMEN DE DATOS
   4. 🔢 TIPOS DE DATOS Y DOMINIOS
   5. 🎯 CARACTERÍSTICAS TÉCNICAS
   6. 📊 POTENCIAL ANALÍTICO
   7. 📋 PREGUNTAS CLAVE
--------------------------------------------------
   8. 🚪 Salir del programa
======================================================================

🎯 Selecciona una sección (número):
```

### ¿Cómo navegar?

1. **Escribe el número** de la sección que quieres leer (del 1 al 7)
2. **Presiona Enter**
3. El programa te mostrará el contenido de esa sección
4. **Presiona Enter nuevamente** para volver al menú principal
5. Para salir, escribe `8` o las palabras `salir`, `exit`, `q`, o `quit`

### Ejemplo de Uso:

```
🎯 Selecciona una sección (número): 1
📖 Cargando sección 1...

╔════════════════════════════════════════════════════════════════════╗
║    🛒 TIENDA AURELION - 🗄️ ESTRUCTURA DE LA BASE DE DATOS          ║
╠════════════════════════════════════════════════════════════════════╣
║ La base de datos Aurelion se compone de las siguientes tablas:    ║
║ ...                                                                 ║
╚════════════════════════════════════════════════════════════════════╝
📊 Contenido: 15 líneas informativas

⏎ Presiona Enter para continuar...
```

---

## ❓ Solución de Problemas Comunes

### Problema 1: "No se encontró el archivo 'DOCUMENTACION.md'"

**Causa:** El archivo `DOCUMENTACION.md` no está en la misma carpeta que `visor_aurelion.py`

**Solución:**
1. Verifica que ambos archivos estén en la misma carpeta
2. Asegúrate de que el nombre del archivo sea exactamente `DOCUMENTACION.md` (en mayúsculas)
3. Si tu archivo tiene otro nombre, renómbralo o modifica el código

### Problema 2: "python no se reconoce como un comando"

**Causa:** Python no está instalado o no está en el PATH del sistema

**Solución:**
1. Instala Python desde [python.org](https://www.python.org/downloads/)
2. Durante la instalación, **marca la casilla** "Add Python to PATH"
3. Reinicia tu terminal después de instalar

### Problema 3: Caracteres raros (╔═╗ aparecen mal)

**Causa:** Tu terminal no soporta caracteres Unicode

**Solución:**
- **Windows:** Usa PowerShell en lugar de CMD, o ejecuta `chcp 65001` antes de correr el programa
- **Mac/Linux:** Tu terminal debería soportarlos por defecto

### Problema 4: El programa se cierra inmediatamente

**Causa:** Estás haciendo doble clic en el archivo .py en lugar de ejecutarlo desde la terminal

**Solución:**
- **NO** hagas doble clic en `visor_aurelion.py`
- **Abre primero** tu terminal, navega a la carpeta, y ejecuta el comando `python visor_aurelion.py`

---

## 🎓 Explicación del Código (Para Aprender)

Si estás empezando en Python, aquí hay una explicación simple de cómo funciona:

### Flujo del Programa:

```
1. El programa busca el archivo DOCUMENTACION.md
2. Lee todo el contenido y lo divide en secciones
3. Muestra un menú con las secciones disponibles
4. Espera a que elijas una opción
5. Muestra el contenido de esa sección con formato bonito
6. Vuelve al menú (repite desde el paso 3)
```

### Funciones Principales:

| Función | ¿Qué hace? |
|---------|------------|
| `cargar_secciones_markdown()` | Lee el archivo y extrae las secciones |
| `mostrar_menu_aurelion()` | Dibuja el menú en pantalla |
| `mostrar_seccion_aurelion()` | Muestra el contenido con formato |
| `mostrar_resumen_aurelion()` | Muestra las estadísticas de la base de datos |
| `main()` | Función principal que coordina todo |

---

## 🚀 Personalización (Opcional)

¿Quieres adaptar el visor a tu propia documentación?

### Cambiar el archivo de entrada:

Edita la línea 182 en `visor_aurelion.py`:

```python
# De:
archivos_posibles = ['DOCUMENTACION.md', 'documentacion.md', 'DOCUMENTACION.MD']

# A:
archivos_posibles = ['MI_ARCHIVO.md', 'DOCUMENTACION.md']
```

### Cambiar los textos del menú:

Busca las funciones que empiezan con `print()` y modifica los textos:

```python
print("           🛒 VISOR DE DOCUMENTACIÓN - TIENDA AURELION")
# Cámbialo a:
print("           📚 MI VISOR PERSONALIZADO")
```

---

## 📚 Recursos para Seguir Aprendiendo

Si este proyecto te ayudó a entender Python, continúa tu aprendizaje con:

- **Tutorial Oficial de Python:** [docs.python.org/es/tutorial](https://docs.python.org/es/3/tutorial/)
- **Curso Gratuito:** [Python para Todos](https://www.py4e.com/lessons)
- **Práctica:** [Exercism - Python Track](https://exercism.org/tracks/python)


---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Puedes usarlo, modificarlo y distribuirlo libremente.

---

## 📞 Contacto y Soporte

¿Tienes preguntas o problemas?

- Contacta al desarrollador: marbinsecagomez@gmail.com
- Revisa el archivo `instrucciones.md` para mejoras técnicas

---

**¡Feliz aprendizaje y buena suerte con Python! 🐍✨**