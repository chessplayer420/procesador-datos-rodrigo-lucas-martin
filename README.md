# procesador-datos-rodrigo-lucas-martin

## Propósito del Proyecto

Aplicación de escritorio para crear modelos de regresión lineal a partir de datasets, sin necesidad de programar. El usuario carga un archivo de datos, elige las variables de entrada y de salida, prepara los datos y crea y evalúa el modelo.

## Requisitos

- **Sistema operativo:** Windows 10/11, Linux o macOS.
- **Python:** Versión 3.13.
- **Gestor de dependencias:** `uv`.


## Estado del proyecto

Versión **0.2.0 (versión previa)**: incluye la carga y preparación de datos, así como la creación y evaluación de modelos de regresión lineal.

### Funcionalidades incluidas
- **Importación de datos** desde archivos CSV, Excel (`.xlsx`, `.xls`) y bases de datos SQLite (`.sqlite`, `.db`) mediante carga asíncrona.
- **Interfaz gráfica** (PySide6) que carga el dataset y lo muestra en una tabla con *scroll* virtual.
- **Selección de columnas**: varias columnas de entrada y una de salida. Se valida que existan, que sean numéricas y que la salida no sea también entrada.
- **Separación en entrenamiento y test** con porcentaje de test y semilla configurables (por defecto 20 % y semilla 42) y resultado reproducible.
- **Detección de valores inexistentes** por columna, en entrenamiento y test por separado.
- **Tratamiento de valores inexistentes**: eliminar filas, rellenar con la media, con la mediana o con un valor constante. La media y la mediana se calculan solo con el conjunto de entrenamiento.
- **Creación y evaluación del modelo de regresión lineal** con los datos preprocesados.
- **Visualización de resultados** mediante un gráfico, la fórmula del modelo y sus métricas (`R²` y `Error Cuadrático Medio (ECM)`).
- **Guardado y carga de modelos** en archivos `.json`, permitiendo añadir o editar una descripción opcional del modelo.
- **Realización de predicciones** introduciendo nuevos valores para las variables de entrada, tanto desde un modelo recién creado como desde uno cargado.

## Instalación y Configuración del Entorno con `uv`

Este proyecto utiliza `uv` para la gestión rápida del entorno virtual y las dependencias de Python. Sigue estos pasos para configurarlo:

**Clonar el repositorio:**
```bash
git clone <URL_DEL_REPOSITORIO>
cd <NOMBRE_DE_LA_CARPETA>
```

**Instalar uv en el equipo:**
- Windows:
```powershell
  powershell -ExecutionPolicy ByPass -c "irm [https://astral.sh/uv/install.ps1](https://astral.sh/uv/install.ps1) | iex"
```
- macOS/Linux:
```bash
  curl -LsSf [https://astral.sh/uv/install.sh](https://astral.sh/uv/install.sh) | sh
```

**Instalar dependencias y crear el entorno:**
```bash
uv sync
```

## Ejecución de la aplicación

Desde la raíz del repositorio:

```bash
uv run python -m src.gui_carga
```

## Formato de los archivos de datos

Para que la aplicación funcione correctamente, el archivo debe cumplir los siguientes requisitos:

- **Formatos y extensiones admitidos:** CSV (`.csv`), Excel (`.xlsx`, `.xls`) y SQLite (`.sqlite`, `.db`).
- **Cabeceras en CSV y Excel:** La primera fila debe contener los nombres de las columnas.
- **Estructura en SQLite:** La base de datos debe contener una única tabla.
- **Tipos de datos y valores inexistentes:** Las columnas de entrada y de salida del modelo deben ser numéricas, y los valores inexistentes se pueden tratar en la propia aplicación.

### Cómo usarla

También puedes empezar directamente pulsando **Cargar modelo guardado** en la barra superior para abrir un archivo `.json` previamente exportado, consultar su fórmula y métricas, editar su descripción y realizar predicciones.

1. Pulsa **Cargar Dataset** y elige un archivo CSV, Excel o SQLite.
2. Selecciona las columnas de entrada (selección múltiple) y la columna de salida, y pulsa **Confirmar Selección**.
3. Indica el porcentaje de test y la semilla, y pulsa **Separar Datos**.
4. Revisa los valores inexistentes detectados, elige una estrategia y pulsa **Aplicar Preprocesado**.
5. Pulsa **Crear Modelo** para entrenar la regresión lineal y revisa el gráfico, la fórmula y las métricas de evaluación. Opcionalmente, escribe notas en el campo de descripción y pulsa **Guardar modelo** para exportarlo en formato `.json`.
6. En la sección **6. Realizar predicciones**, introduce los valores numéricos de las variables de entrada y pulsa **Realizar predicción**.

## Limitaciones conocidas

- **Solo admite variables numéricas:** Seleccionar columnas no numéricas provocará un error de validación.
- **Bases de datos SQLite de una sola tabla:** No permite seleccionar entre múltiples tablas dentro de un mismo archivo SQLite.
- **Predicciones individuales:** Las predicciones se introducen valor a valor desde la interfaz (no soporta predicción por conjuntos)
- **Codificación de archivos CSV:** Los archivos de texto deben estar en UTF-8.

## Pruebas

```bash
uv run pytest
```

## Contribuir

Consulta [CONTRIBUTING.md](CONTRIBUTING.md) para el flujo de ramas, el estilo de commits y el procedimiento de release.

