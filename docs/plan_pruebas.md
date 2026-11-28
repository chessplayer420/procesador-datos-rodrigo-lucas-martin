# Plan de Pruebas Funcionales (#118)

Este documento recoge los casos de prueba funcionales manuales que deben ejecutarse desde la interfaz gráfica de la aplicación antes de publicar la release final. Todos los pasos están redactados para que cualquier persona pueda ejecutarlos sin mirar el código ni recibir ayuda externa.

**Arranque previo de la aplicación:**
Antes de iniciar las pruebas, abrir una terminal en la raíz del repositorio (rama `dev`) y ejecutar:
```bash
uv run python -m src.gui_carga

**Datos de prueba**
-housing.csv: Tiene formato .csv, tiene un total de 20.640 filas y 10 columnas(de las cuales se han usado en las pruebas median_income, housing_median_age, total_rooms, total_bedrooms, median_house_value, ocean_proximity), 207 valores nulos en la columna de total_bedrooms y una columna no numerica(ocean_proximity).

-housing.xlsx: Tiene formato excel, tiene un total de 20.640 filas y 10 columnas(de las cuales se han usado en las pruebas "median_income","total_bedrooms","median_house_value"), 207 valores nulos en la columna de total_bedrooms y una columna no numerica(ocean_proximity).

-housing.db: Tiene formato SQlite, tiene un total de 20.640 filas y 10 columnas(de las cuales se han usado en las pruebas "median_income","total_bedrooms","median_house_value"), 207 valores nulos en la columna de total_bedrooms y una columna no numerica(ocean_proximity).

-vacio.csv: Archivo utilizado en pruebas en las que se pedia que saltara un error para comprobar como respondia el programa. 

-vacio.json: Archivo utilizado en pruebas en las que se pedia que saltara un error para comprobar como respondia el programa.

**Casos de prueba: Carga, Selección, Separación y Preprocesado**

CP-01. Carga de dataset válido en formato CSV y visualización fluida
    Historia: #10, #14, #37
    Objetivo: comprobar que la aplicación carga correctamente un archivo CSV grande, muestra todas sus filas sin bloquearse y actualiza la barra de estado.
    Precondiciones: la aplicación está abierta y no hay ningún dataset ni modelo cargado. Los botones de los pasos 2 a 6 aparecen deshabilitados.
    Datos de prueba: archivo housing.csv(ver sección "Datos de prueba"), situado en data/.
    Pasos:
       1. Pulsar el botón "Cargar Dataset" en la sección "1. Cargar datos".
       2. En el explorador de archivos, ir a la carpeta data/ del proyecto, seleccionar housing.csv y pulsar "Abrir".
       3. Mientras aparece la barra de carga, arrastrar la ventana por la barra de título para comprobar que sigue respondiendo.
       4. Al aparecer el mensaje emergente de confirmación, pulsar "OK".
       5. En la tabla de la sección "1. Cargar datos", arrastrar la barra de desplazamiento vertical hasta la última fila.

    Resultado:
        1. La ventana no se bloquea durante la carga y se muestra un mensaje emergente confirmando la carga de 20.640 filas y 10 columnas.
        2. El campo de ruta muestra la ruta completa de housing.csv y la barra de estado inferior indica Dataset: housing.csv (20.640 filas).
        3. La tabla permite desplazarse con fluidez hasta la fila 20.640 sin tirones y se habilita la sección "2. Seleccionar columnas".

CP-02. Carga de dataset válido en formato Excel
    Historia: #10, #14
    Objetivo: comprobar que la aplicación importa y visualiza correctamente un archivo Excel (.xlsx).
    Precondiciones: la aplicación está abierta.
    Datos de prueba: archivo housing.xlsx (ver sección "Datos de prueba"), situado en data/.
    Pasos:
        1. Pulsar el botón "Cargar Dataset" en la sección "1. Cargar datos".
        2. En el explorador de archivos, ir a la carpeta data/, seleccionar housing.xlsx y pulsar "Abrir".
        3. Cuando aparezca el mensaje de confirmación, pulsar "OK".

    Resultado: aparece el mensaje confirmando la carga de 20.640 filas y 10 columnas, la tabla muestra las 10 columnas de housing.xlsx y la barra de estado muestra Dataset: housing.xlsx (20.640 filas).

CP-03. Carga de dataset válido desde base de datos SQLite
    Historia: #10, #14
    Objetivo: comprobar que la aplicación importa y visualiza correctamente una base de datos SQLite (.db).
    Precondiciones: la aplicación está abierta.
    Datos de prueba: archivo housing.db (ver sección "Datos de prueba"), situado en data/.
    Pasos:
       1. Pulsar el botón "Cargar Dataset" en la sección "1. Cargar datos".
       2. En el explorador de archivos, ir a la carpeta data/, seleccionar housing.db y pulsar "Abrir".
       3. Cuando aparezca el mensaje de confirmación, pulsar "OK".

    Resultado: aparece el mensaje confirmando la carga de 20.640 filas y 10 columnas, la tabla muestra los registros de housing.db y la barra de estado muestra Dataset: housing.db (20.640 filas).

CP-04. Intento de carga de un archivo CSV vacío (escenario de error)
    Historia: #10, #14, #37
    Objetivo: comprobar que la aplicación rechaza un archivo CSV vacío mostrando un mensaje claro sin cerrarse ni mostrar trazas técnicas.
    Precondiciones: la aplicación está abierta y no hay ningún dataset cargado.
    Datos de prueba: archivo temporal vacio.csv (0 bytes) creado en data/.
    Pasos:
        1. Fuera de la aplicación, entrar en la carpeta local data/ del proyecto y crear un archivo de texto completamente vacío llamado vacio.csv.
        2. En la aplicación, pulsar el botón "Cargar Dataset".
        3. Seleccionar data/vacio.csv y pulsar "Abrir".
    Resultado: aparece una ventana emergente de error explicando que no se pudo cargar el archivo(sin trazas de Python ni texto técnico de librerías). La aplicación sigue abierta y operativa, la tabla permanece vacía y la sección "2. Seleccionar columnas" sigue deshabilitada.

