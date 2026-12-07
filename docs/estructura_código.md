# Estructura del Código

La aplicación está organizada separando la **lógica de dominio** (importación, preprocesamiento y modelado/persistencia/predicción) de la **interfaz gráfica de usuario (GUI)** construida con PySide6. Esta separación facilita el mantenimiento, permite probar la lógica de forma automatizada con `pytest` sin depender de una pantalla gráfica y mantiene el código claro ante nuevas incorporaciones.

---

## Organización general del repositorio

- **`src/`**: Código fuente principal de la aplicación (módulos de lógica y ventana gráfica).
- **`tests/`**: Pruebas unitarias y de integración ejecutadas con `pytest`.
- **`docs/`**: Documentación técnica, investigaciones, calidad y arquitectura del proyecto.
- **`prototipos/`**: Scripts de prueba de concepto (*PoC*) desarrollados durante las fases de investigación.
- **`data/`**: Carpeta local (ignorada por Git) para conjuntos de datos y modelos guardados; no debe subirse al repositorio.

---

## Módulos de la aplicación y responsabilidad de cada uno

### `src/importacion.py` — Importación y validación inicial de datos
- **Responsabilidad:** Cargar conjuntos de datos desde archivos **CSV** (`.csv`), **Excel** (`.xlsx`, `.xls`) y bases de datos **SQLite** (`.sqlite`, `.db`).
- **Funciones principales:** Valida la existencia y legibilidad del archivo, comprueba las reglas de formato (primera fila como cabecera en CSV/Excel y base de datos con una única tabla en SQLite) y devuelve un `pandas.DataFrame` listo para su inspección y selección de columnas.

### `src/preprocesado.py` — Selección, partición y tratamiento de valores inexistentes
- **Responsabilidad:** Gestionar la preparación de los datos antes del entrenamiento del modelo.
- **Funciones principales:**
  - Validar la selección de columnas de entrada (*features*) y salida (*target*): existencia, tipo numérico y ausencia de solapamiento entre entrada y salida.
  - Dividir el conjunto de datos en entrenamiento y prueba (*train/test*) con porcentaje y semilla configurables (por defecto `20 %` de test y semilla `42`).
  - Detectar valores inexistentes por columna en entrenamiento y prueba por separado y aplicar estrategias de tratamiento (eliminar filas, imputar con la media, imputar con la mediana o rellenar con un valor constante), calculando media y mediana exclusivamente sobre entrenamiento para evitar fuga de datos.

### `src/modelo.py` — Entrenamiento, evaluación, persistencia y predicción
- **Responsabilidad:** Encapsular la creación, persistencia y uso de modelos de regresión lineal.
- **Funciones principales:**
  - Entrenar el modelo lineal sobre los conjuntos de entrenamiento y evaluarlo en entrenamiento y prueba (coeficientes, intercepto, fórmula y métricas como `R²` y Error Cuadrático Medio `ECM`).
  - Gestionar metadatos como la descripción del modelo.
  - Guardar y cargar modelos en formato **`.json`** (normalizando rutas y validando la estructura del archivo al cargar).
  - Calcular predicciones de salida a partir de nuevos valores numéricos de entrada (aceptando punto o coma decimal).

### `src/gui_carga.py` — Interfaz gráfica de usuario (PySide6)
- **Responsabilidad:** Proporcionar la ventana principal (`VentanaCargaDatos`) y los componentes visuales de todo el flujo: carga de datos, selección de columnas, separación *train/test*, preprocesado de nulos, creación/evaluación/guardado/carga de modelos y realización de predicciones.
- **Componentes destacados:**
  - `ModeloTablaDataFrame` (`QAbstractTableModel`): modelo con *scroll* virtual para visualizar datasets grandes sin instanciar una celda por registro.
  - `HiloCargaDataset` (`QThread`): ejecuta la importación de archivos en segundo plano para evitar bloquear la interfaz.
  - Traducción de errores técnicos a mensajes comprensibles para el usuario y actualización del estado de los controles y la barra de estado.

---

## Relación entre los módulos de lógica y la interfaz gráfica

La comunicación entre la interfaz gráfica y los módulos de lógica sigue un flujo unidireccional controlado por eventos de la GUI:

1. **La interfaz captura la acción del usuario:** Clic en botones (como **Cargar Dataset**, **Confirmar Selección**, **Separar Datos**, **Aplicar Preprocesado**, **Crear Modelo**, **Guardar modelo**, **Cargar modelo guardado** o **Realizar predicción**), selección de columnas o edición de campos.
2. **La GUI delega el cálculo a `src/` (`importacion.py`, `preprocesado.py`, `modelo.py`):** `gui_carga.py` no implementa algoritmos de división, imputación, ajuste de regresión o serialización JSON directamente en los *widgets*, sino que invoca las funciones de los módulos de lógica pasando los datos y parámetros correspondientes.
3. **Los módulos de lógica devuelven resultados o lanzan excepciones:** Si la operación tiene éxito, devuelven los datos transformados, el diccionario del modelo o el valor predicho; si ocurre un problema de validación, formato o archivo, lanzan excepciones específicas o `ValueError` / errores de E/S.
4. **La GUI actualiza la vista o informa del error:** `VentanaCargaDatos` refresca tablas, etiquetas, gráficos y estado de los botones, o bien traduce la excepción en un mensaje amigable mediante `formatear_error_amigable` y lo muestra en un cuadro de diálogo.

De este modo, los módulos de lógica permanecen desacoplados de PySide6 y pueden reutilizarse o verificarse mediante pruebas automáticas sin necesidad de abrir la ventana gráfica.