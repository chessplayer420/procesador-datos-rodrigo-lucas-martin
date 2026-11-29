# Plan de Pruebas Funcionales (#118)

Este documento recoge los casos de prueba funcionales manuales que deben ejecutarse desde la interfaz gráfica de la aplicación antes de publicar la release final. Todos los pasos están redactados para que cualquier persona pueda ejecutarlos sin mirar el código ni recibir ayuda externa.

Arranque previo de la aplicación:
Antes de iniciar las pruebas, abrir una terminal en la raíz del repositorio (rama `dev`) y ejecutar:
```bash
uv run python -m src.gui_carga

Datos de prueba
-housing.csv: Tiene formato .csv, tiene un total de 20.640 filas y 10 columnas(de las cuales se han usado en las pruebas median_income, housing_median_age, total_rooms, total_bedrooms, median_house_value, ocean_proximity), 207 valores nulos en la columna de total_bedrooms y una columna no numerica(ocean_proximity).

-housing.xlsx: Tiene formato excel, tiene un total de 20.640 filas y 10 columnas(de las cuales se han usado en las pruebas "median_income","total_bedrooms","median_house_value"), 207 valores nulos en la columna de total_bedrooms y una columna no numerica(ocean_proximity).

-housing.db: Tiene formato SQlite, tiene un total de 20.640 filas y 10 columnas(de las cuales se han usado en las pruebas "median_income","total_bedrooms","median_house_value"), 207 valores nulos en la columna de total_bedrooms y una columna no numerica(ocean_proximity).

-vacio.csv: Archivo utilizado en pruebas en las que se pedia que saltara un error para comprobar como respondia el programa. 

-vacio.json: Archivo utilizado en pruebas en las que se pedia que saltara un error para comprobar como respondia el programa.

Casos de prueba: Carga, Selección, Separación y Preprocesado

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

CP-05. Selección válida de columnas de entrada y salida
    Historia: #11
    Objetivo: comprobar que el usuario puede seleccionar varias columnas de entrada y una de salida y visualizar la vista previa confirmada.
    Precondiciones: el archivo housing.csv está cargado en la aplicación (tras ejecutar CP-01).
    Datos de prueba: housing.csv; entradas: median_income, housing_median_age; salida: median_house_value.
    Pasos:
        1. En la sección "2. Seleccionar columnas", desplegar el selector "Columna de salida (Target):" y elegir median_house_value.
        2. Comprobar que median_house_value aparece deshabilitada en la lista "Columnas de entrada (Features):".
        3. En la lista "Columnas de entrada (Features):", hacer clic sobre median_income y housing_median_age.
        4. Pulsar el botón "Confirmar Selección".
        5. En el mensaje de confirmación, pulsar "OK".
    Resultado: el texto bajo el botón indica Entrada(features): median_income, housing_median_age y Salida(target): median_house_value. La tabla de vista previa muestra esas 3 columnas (con median_house_value(salida) resaltada en azul) y se habilita la sección "3. Separar datos (Train / Test)".

CP-06. Error al seleccionar una columna no numérica
    Historia: #11
    Objetivo: comprobar que la aplicación impide confirmar una selección que incluya columnas de texto.
    Precondiciones: el archivo housing.csv está cargado en la aplicación.
    Datos de prueba: housing.csv; entrada no numérica: ocean_proximity; salida: median_house_value.
    Pasos:
        1. En la sección "2. Seleccionar columnas", elegir median_house_value en "Columna de salida (Target):".
        2. Desmarcar cualquier columna previa en "Columnas de entrada (Features):" y marcar únicamente ocean_proximity.
        3. Pulsar el botón "Confirmar Selección".
    Resultado: aparece un mensaje emergente de aviso indicando que las columnas seleccionadas deben ser numéricas(mencionando ocean_proximity). La selección no se confirma y el botón "Separar Datos" permanece deshabilitado.

CP-07. Separación válida en entrenamiento y test con valores por defecto
    Historia: #41
    Objetivo: comprobar que los datos se dividen en los porcentajes exactos y de forma reproducible usando semilla.
    Precondiciones: housing.csv está cargado y se ha confirmado la selección de entrada median_income y salida median_house_value.
    Datos de prueba: housing.csv; % Test: 20; Semilla: 42.
    Pasos:
        1. En la sección "3. Separar datos (Train / Test)", comprobar que el campo "% Test:" contiene 20, la etiqueta adyacente muestra → Entrenamiento: 80 % y "Semilla:" contiene 42.
        2. Pulsar el botón "Separar Datos".
        3. Pulsar "OK" en el mensaje de éxito.
    Reusltado: la sección muestra Entrenamiento: 16.512 filas | Test: 4.128 filas(20 % de 20.640 = 4.128). Al no tener nulos esas columnas, la sección "4. Preprocesar (Valores Nulos)" indica que no hay valores inexistentes y el botón "Crear Modelo" se habilita.    

CP-08. Separación con valores límite válidos en el porcentaje de test (1 y 99)
    Historia: #41
    Objetivo: comprobar que la aplicación acepta los valores límite válidos 1 y 99 para el porcentaje de test.
    Precondiciones: housing.csv está cargado con columnas median_income (entrada) y median_house_value (salida) confirmadas.
    Datos de prueba: housing.csv; % Test: 1 y luego 99; Semilla: 42.
    Pasos:
        1. En el campo "% Test:", borrar el valor actual y escribir 1.
        2. Comprobar que la etiqueta de entrenamiento cambia a, Entrenamiento: 99 %.
        3. Pulsar "Separar Datos" y cerrar el aviso de éxito con "OK".
        4.Borrar el campo "% Test:", escribir 99 y comprobar que la etiqueta cambia a, Entrenamiento: 1 %.
        5. Pulsar "Separar Datos" y cerrar el aviso de éxito con "OK".
    Resultado:ambos valores límite son aceptados. Con 1 %, ambos conjuntos tienen al menos 206 filas de test y suman exactamente 20.640 filas(20.433 entrenamiento y 207 test con redondeo al alza); con 99 %, suman 20.640 filas(206 entrenamiento y 20.434 test). El botón "Crear Modelo" se habilita en ambos casos.

CP-09. Separación con valores límite no válidos en el porcentaje de test (0 y 100)
    Historia: #41
    Objetivo: comprobar que la aplicación rechaza porcentajes de test fuera del rango permitido (0 y 100).
    Precondiciones: housing.csv está cargado con columnas median_income (entrada) y median_house_value (salida) confirmadas, sin haber separado todavía.
    Datos de prueba: housing.csv; % Test: 0 y luego 100; Semilla: 42.
    Pasos:
        1. En el campo "% Test:", borrar el valor actual y escribir 0.
        2. Pulsar el botón "Separar Datos".
        3. Cerrar el mensaje de error con "OK".
        4. En el campo "% Test:", borrar el valor y escribir 100.
        5. Pulsar el botón "Separar Datos".
    Resultado: tanto con 0 como con 100 aparece un mensaje de error indicando que el porcentaje de test debe estar entre 1 y 99. No se realiza la división y el botón "Crear Modelo" permanece deshabilitado.

CP-10. Preprocesado de valores inexistentes: eliminación de filas
    Historia: #26
    Objetivo: comprobar que se detectan los 207 valores inexistentes de total_bedrooms y que al eliminar filas desaparecen los nulos y se habilita la creación del modelo.
    Precondiciones: housing.csv está cargado.
    Datos de prueba: housing.csv; entrada: total_bedrooms; salida: median_house_value; % Test: 20; Semilla: 42; estrategia: Eliminar filas con valores inexistentes.
    Pasos:
        1. En "2. Seleccionar columnas", elegir median_house_value como salida, marcar total_bedrooms como entrada y pulsar "Confirmar Selección" (confirmar con "OK").
        2. En "3. Separar datos (Train / Test)", dejar % Test en 20 y Semilla en 42, pulsar "Separar Datos" y cerrar el aviso.
        3. Revisar la tabla de la sección "4. Preprocesar (Valores Nulos)".
        4. Seleccionar "Eliminar filas con valores inexistentes" en el desplegable "Estrategia:".
        5. Pulsar "Aplicar Preprocesado" y confirmar con "OK".
    Resultado: antes de preprocesar, la suma de nulos detectados entre entrenamiento y test en total_bedrooms es 207 y "Crear Modelo" está deshabilitado. Tras aplicar el preprocesado, la suma de filas restantes entre entrenamiento y test es 20.433(20.640 - 207), el reporte indica que no quedan valores inexistentes y "Crear Modelo" se habilita.

CP-11. Preprocesado de valores inexistentes: rellenar con la media
    Historia: #26
    Objetivo: comprobar que los valores inexistentes se imputan con la media sin perder ninguna fila del dataset.
    Precondiciones: housing.csv está cargado con total_bedrooms(entrada) y median_house_value(salida) confirmadas, y separado con % Test = 20 y Semilla = 42.
    Datos de prueba: housing.csv; estrategia: Rellenar con la media.
    Pasos:
        1. En la sección "4. Preprocesar (Valores Nulos)", seleccionar "Rellenar con la media" en "Estrategia:".
        2. Pulsar "Aplicar Preprocesado" y cerrar el aviso con "OK".

    Resultado: se conservan exactamente 16.512 filas de entrenamiento y 4.128 filas de test(20.640 en total), el reporte indica que no quedan valores inexistentes y "Crear Modelo" se habilita.

CP-12. Preprocesado de valores inexistentes: rellenar con la mediana
    Historia: #26
    Objetivo: comprobar que los valores inexistentes se imputan con la mediana conservando todas las filas.
    Precondiciones: housing.csv está cargado con total_bedrooms(entrada) y median_house_value(salida) confirmadas, y recién separado con % Test = 20 y Semilla = 42.
    Datos de prueba: housing.csv; estrategia: Rellenar con la mediana.
    Pasos:
        1. En la sección "4. Preprocesar (Valores Nulos)", seleccionar "Rellenar con la mediana" en "Estrategia:".
        2. Pulsar "Aplicar Preprocesado" y cerrar el aviso con "OK".
    Resultado: se conservan 16.512 filas de entrenamiento y 4.128 filas de test, desaparecen los 207 valores inexistentes y "sCrear Modelo" se habilita.

CP-13. Preprocesado de valores inexistentes: rellenar con valor constante(válido y error)
    Historia: #26
    Objetivo: comprobar que la estrategia de valor constante rechaza valores no numéricos y acepta un valor numérico válido.
    Precondiciones: housing.csv está cargado con total_bedrooms(entrada) y median_house_value(salida) confirmadas, y recién separado con % Test = 20 y Semilla = 42.
    Datos de prueba: housing.csv; estrategia: Rellenar con valor constante; valor inválido: texto; valor válido: 0.
    Pasos:
        1. En la sección "4. Preprocesar (Valores Nulos)", elegir "Rellenar con valor constante" en "Estrategia:" y verificar que el campo de valor constante se habilita.
        2. Escribir texto en el campo de valor constante y pulsar "Aplicar Preprocesado".
        3. Cerrar el mensaje emergente de error con "OK". 
        4. Borrar texto, escribir 0 y pulsar "Aplicar Preprocesado".
        5. Pulsar "OK" en el mensaje de éxito.
    Resultado: con texto aparece un mensaje de error claro y los 207 nulos siguen sin modificarse. Con 0 se rellenan los 207 valores inexistentes manteniendo 16.512 filas en entrenamiento y 4.128 en test, y "Crear Modelo" se habilita.

CP-14. Creación y evaluación de un modelo de regresión lineal simple
    Historia: #13, #16, #37
    Objetivo: comprobar que se crea un modelo con una columna de entrada mostrando su fórmula, métricas en entrenamiento y test, gráfico con recta de ajuste y actualización de la barra de estado.
    Precondiciones: `housing.csv` está cargado, se ha confirmado la selección de entrada `median_income` y salida `median_house_value`, y se ha separado con `% Test = 20` y `Semilla = 42`.
    Datos de prueba: `housing.csv` (ver sección "Datos de prueba"); entrada: `median_income`; salida: `median_house_value`.
    Pasos:
        1. En la sección "5. Crear y evaluar modelo", pulsar el botón " Crear Modelo".
        2. Cuando aparezca el mensaje emergente de confirmación, pulsar "OK".
        3. Revisar la etiqueta "Fórmula del modelo:", la tabla de métricas, el gráfico y la barra de estado inferior.
    Resultado esperado:
         La fórmula sigue el formato `median_house_value = <coef>  median_income + <intercepto>` sin combinaciones del tipo `+ -`.
         La tabla muestra valores numéricos con 4 decimales para R² (Coef. Determinación) y Error Cuadrático Medio (ECM) en las columnas Entrenamiento y Test (con R^2 entre 0 y 1 y ECM positivo).
         El gráfico muestra los puntos de Entrenamiento (azul), Test (naranja) y una línea roja etiquetada "Recta de ajuste", con `median_income` en el eje horizontal y `median_house_value` en el eje vertical.
         Se habilitan el campo "Descripción (opcional):", el botón "Guardar modelo" y la sección "6. Realizar predicciones".
         La barra de estado muestra `Modelo: Creado` y `Cambios sin guardar`.

CP-15. Creación y evaluación de un modelo de regresión lineal múltiple
    Historia: #13, #16
    Objetivo: comprobar que con varias columnas de entrada el gráfico cambia a valor real frente a valor predicho y la fórmula incluye todas las entradas.
    Precondiciones: `housing.csv` está cargado en la aplicación.
    Datos de prueba: `housing.csv`; entradas: `median_income`, `housing_median_age`; salida: `median_house_value`; `% Test`: `20`; `Semilla`: `42`.
    Pasos:
        1. En la sección "2. Seleccionar columnas", elegir `median_house_value` como salida, marcar `median_income` y `housing_median_age` como entradas y pulsar " Confirmar Selección" (pulsar "OK").
        2. En la sección "3. Separar datos (Train / Test)", pulsar " Separar Datos" (pulsar "OK").
        3. En la sección "5. Crear y evaluar modelo", pulsar " Crear Modelo" (pulsar "OK").
    Resultado esperado:
        La fórmula incluye ambos términos (`median_income` y `housing_median_age`) más el término independiente.
        La tabla de métricas muestra los 4 valores numéricos (R^2 y ECM para entrenamiento y test).
        El gráfico muestra los ejes "Valor real" y "Valor predicho" con puntos de entrenamiento y test y una línea roja discontinua etiquetada "Valor real = Predicho".

CP-16. Escritura de descripción multilínea y reinicio al crear un nuevo modelo
    Historia: #114
    Objetivo: comprobar que el área de descripción admite varias líneas, indica que es opcional y se vacía automáticamente al crear un modelo nuevo.
    Precondiciones: hay un modelo creado en la aplicación (tras ejecutar CP-14 o CP-15).
    Datos de prueba: texto de descripción en dos líneas:
      Línea 1: `Modelo de prueba para vivienda.`
      Línea 2: `Entrenado con semilla 42 y 20% de test.`
    Pasos:
     1. En la sección "5. Crear y evaluar modelo", comprobar que la etiqueta sobre el cuadro de texto indica "Descripción (opcional):".
     2. Hacer clic en el cuadro de descripción y escribir las dos líneas indicadas pulsando `Enter` entre ellas.
     3. Pulsar nuevamente el botón " Crear Modelo" y cerrar el mensaje de confirmación con "OK".
    Resultado esperado: el campo acepta el texto en varias líneas sin problemas. Al crear el nuevo modelo, el cuadro "Descripción (opcional):" queda completamente vacío y vuelve a mostrar el texto guía de ejemplo.   

CP-17. Guardado del modelo con descripción, extensión automática y ruta con espacios y letra ñ
    Historia: #21, #20, #37
    Objetivo: comprobar que el modelo se guarda en formato `.json` con toda la información requerida (sin datos del dataset ni gráficos), añadiendo `.json` automáticamente y funcionando en rutas con espacios, tildes y `ñ`.
    Precondiciones: hay un modelo creado a partir de `housing.csv` con `median_income` (entrada) y `median_house_value` (salida), y con el texto `Modelo de precios en España` escrito en "Descripción (opcional):".
    Datos de prueba: carpeta `data/Modelos España/` (crear si no existe); nombre sin extensión: `modelo_básico`.
    Pasos:
     1. En la sección "5. Crear y evaluar modelo", pulsar el botón " Guardar modelo".
     2. En el diálogo de guardado, navegar hasta `data/` y crear (o entrar en) la subcarpeta `Modelos España`.
     3. En el campo de nombre de archivo, escribir `modelo_básico` (sin escribir `.json`) y pulsar "Guardar".
     4. Comprobar el mensaje emergente de confirmación y pulsar "OK".
     5. Abrir el archivo `data/Modelos España/modelo_básico.json` con cualquier editor de texto para inspeccionar su contenido.
    Resultado esperado:
      El mensaje de confirmación muestra la ruta completa terminada en `modelo_básico.json`.
      La barra de estado cambia de ` Cambios sin guardar` a ` Guardado`.
      El archivo JSON contiene únicamente las claves `coeficientes`, `intercepto`, `formula`, `features` (`["median_income"]`), `target` (`"median_house_value"`), `descripcion` (`"Modelo de precios en España"`) y `metricas` (`r2_train`, `r2_test`, `ecm_train`, `ecm_test`). No contiene filas del dataset ni imágenes o gráficos. 

CP-18. Guardado con descripción vacía, cancelación y confirmación de sobrescritura
    Historia: #21
    Objetivo: comprobar que la aplicación avisa si la descripción está vacía sin impedir guardar, no muestra error al cancelar el diálogo y pide confirmación antes de sobrescribir un archivo existente.
    Precondiciones: existe un modelo creado cuya caja "Descripción (opcional):" está completamente vacía y ya existe el archivo `data/Modelos España/modelo_básico.json` (de CP-17).
    Datos de prueba: archivo existente `data/Modelos España/modelo_básico.json`.
    Pasos:
     1. Pulsar el botón " Guardar modelo".
     2. Al aparecer el aviso indicando que el modelo no tiene descripción, pulsar "Sí" (o "Yes").
     3. En el diálogo de guardado, pulsar "Cancelar" (o cerrar la ventana con la `X`).
     4. Pulsar de nuevo " Guardar modelo", aceptar el aviso de descripción vacía con "Sí", seleccionar `data/Modelos España/modelo_básico.json` y pulsar "Guardar".
     5. En la ventana de confirmación de sobrescritura, pulsar "No".
     6. Repetir el paso 4 y esta vez pulsar "Sí" en la confirmación de sobrescritura. Pulsar "OK" en el mensaje de guardado.
    Resultado esperado:
      Al tener descripción vacía aparece un aviso, pero pulsar "Sí" permite continuar al diálogo de guardado.
      Al cancelar el diálogo no se guarda nada y no aparece ningún mensaje de error.
      Al elegir un archivo existente aparece una pregunta de confirmación antes de sobrescribirlo; pulsar "No" cancela la escritura y pulsar "Sí" guarda el archivo correctamente con `"descripcion": ""`.  
---

CP-19. Carga de un modelo guardado desde disco
    Historia: #8, #37
    Objetivo: comprobar que un modelo guardado en JSON puede cargarse al iniciar la aplicación sin necesidad del dataset original.
    Precondiciones: la aplicación se acaba de abrir (sin ningún dataset cargado) y existe un archivo de modelo válido guardado en `data/Modelos España/modelo_básico.json` (con la descripción `Modelo de precios en España`, como en CP-17).
    Datos de prueba: `data/Modelos España/modelo_básico.json`.
    Pasos:
     1. En la parte superior de la ventana, pulsar el botón " Cargar modelo guardado".
     2. Seleccionar `data/Modelos España/modelo_básico.json` y pulsar "Abrir".
     3. Pulsar "OK" en el mensaje de confirmación.
    Resultado esperado:
      Se muestran la fórmula exacta, las 4 métricas (R^2 y ECM en entrenamiento y test) y el texto `Modelo de precios en España` dentro de "Descripción (opcional):".
      El área del gráfico indica que el modelo cargado no almacena los datos del dataset original.
      La sección "6. Realizar predicciones" se habilita mostrando el campo `median_income:` y el botón " Guardar modelo" queda habilitado.
      La barra de estado muestra `Dataset: Ninguno`, `Modelo: Cargado (modelo_básico.json)` y ` Guardado`.

CP-20. Modificación de la descripción en un modelo cargado y persistencia
    Historia: #114, #21, #8, #37
    Objetivo: comprobar que se puede editar la descripción de un modelo cargado, la barra de estado indica cambios sin guardar y el cambio persiste al guardarlo y volver a cargarlo.
    Precondiciones: el modelo `data/Modelos España/modelo_básico.json` está cargado en la aplicación (tras ejecutar CP-19).
    Datos de prueba: nueva descripción: `Descripción actualizada tras revisión en pruebas.`
    Pasos:
     1. En "Descripción (opcional):", borrar el texto actual y escribir `Descripción actualizada tras revisión en pruebas.`.
     2. Comprobar la barra de estado inferior.
     3. Pulsar " Guardar modelo", elegir `data/Modelos España/modelo_básico.json`, confirmar sobrescritura con "Sí" y pulsar "OK".
     4. Cerrar y volver a abrir la aplicación.
     5. Pulsar " Cargar modelo guardado", seleccionar `data/Modelos España/modelo_básico.json` y pulsar "OK".
    Resultado esperado:
      Al modificar el texto, la barra de estado cambia inmediatamente a ` Cambios sin guardar`.
      Al guardar, cambia a ` Guardado`.
      Al reabrir la aplicación y cargar el archivo, el cuadro "Descripción (opcional):" muestra exactamente `Descripción actualizada tras revisión en pruebas.`.

CP-21. Intento de carga de un archivo de modelo JSON corrupto o incompleto (escenario de error)
    Historia: #8, #37
    Objetivo: comprobar que la aplicación rechaza archivos JSON mal formados o sin la estructura de modelo mostrando un mensaje claro sin trazas técnicas.
    Precondiciones: la aplicación está abierta.
    Datos de prueba: archivo temporal `data/modelo_invalido.json` con contenido corrupto.
    Pasos:
     1. Fuera de la aplicación, crear en `data/` un archivo llamado `modelo_invalido.json` cuyo contenido sea `{ "clave_falsa": 123 ` (JSON mal formado).
     2. En la aplicación, pulsar " Cargar modelo guardado".
     3. Seleccionar `data/modelo_invalido.json` y pulsar "Abrir".
    Resultado esperado: aparece un mensaje emergente de error indicando que el archivo no tiene un formato de modelo válido o está dañado (sin trazas de Python ni textos técnicos). La aplicación continúa funcionando con normalidad.

CP-22. Predicción válida con un modelo recién creado (punto y coma decimal)
    Historia: #22
    Objetivo: comprobar que el modelo recién creado calcula la predicción correctamente aceptando tanto punto como coma decimal.
    Precondiciones: hay un modelo simple recién creado con `housing.csv`, entrada `median_income`, salida `median_house_value`, `% Test = 20` y `Semilla = 42`.
    Datos de prueba: `median_income = 3.5` y posteriormente `median_income = 3,5`.
    Pasos:
     1. En la sección "6. Realizar predicciones", escribir `3.5` en el campo `median_income:`.
     2. Pulsar el botón " Realizar predicción" y anotar el valor mostrado.
     3. Borrar el campo, escribir `3,5` y pulsar " Realizar predicción".
    Resultado esperado: el resultado mostrado en la etiqueta azul tiene el formato `median_house_value = <valor>` con 4 decimales como máximo, es coherente con sustituir `3.5` en la fórmula mostrada en la sección 5 y produce exactamente el mismo resultado con `3.5` que con `3,5`.

CP-23. Predicción con un modelo cargado desde disco y valor límite cero
    Historia: #22
    Objetivo: comprobar que se pueden hacer predicciones usando un modelo cargado sin dataset y que introducir `0` devuelve el término independiente del modelo.
    Precondiciones: la aplicación se ha iniciado sin dataset y se ha cargado `data/Modelos España/modelo_básico.json` (con entrada `median_income` y salida `median_house_value`).
    Datos de prueba: `median_income = 0` y posteriormente `median_income = 5`.
    Pasos:
     1. Anotar el término independiente que aparece al final de la "Fórmula del modelo:" en la sección 5.
     2. En la sección "6. Realizar predicciones", escribir `0` en `median_income:` y pulsar " Realizar predicción".
     3. Escribir `5` en `median_income:` y pulsar " Realizar predicción".
    Resultado esperado: al introducir `0`, el resultado `median_house_value = <valor>` coincide con el término independiente de la fórmula del modelo (salvo redondeo al cuarto decimal). Al introducir `5`, devuelve el valor numérico correspondiente a sustituir `median_income = 5` en la fórmula.

CP-24. Predicción con valores no válidos (campo vacío y texto no numérico)
    Historia: #22, #37
    Objetivo: comprobar que la aplicación impide predecir cuando falta un dato o se introduce texto no numérico.
    Precondiciones: hay un modelo creado o cargado con la sección "6. Realizar predicciones" habilitada.
    Datos de prueba: campo `median_income` vacío y posteriormente con el texto `abc`.
    Pasos:
     1. Dejar vacío el campo `median_income:` y pulsar " Realizar predicción".
     2. Cerrar el aviso con "OK".
     3. Escribir `abc` en `median_income:` y pulsar " Realizar predicción".
     4. Cerrar el aviso con "OK".
    Resultado esperado: en ambos intentos aparece una ventana emergente de aviso indicando claramente qué campo tiene un dato vacío o no numérico (sin trazas de Python), no se calcula ninguna predicción errónea y la aplicación sigue operativa.
    
CP-25. Distribución de la ventana y redimensionamiento en resolución 1366 × 768
    Historia: #37
    Objetivo: comprobar que todos los controles son visibles y utilizables en una pantalla de `1366 × 768` píxeles sin cortes ni solapamientos.
    Precondiciones: la aplicación está abierta.
    Datos de prueba: ninguno.
    Pasos:
     1. Ajustar el tamaño de la ventana (o probar en un monitor configurado a `1366 × 768` píxeles) para que no exceda `1366 × 768` píxeles.
     2. Reducir también el ancho de la ventana hasta su tamaño mínimo permitido y volver a ampliarla.
     3. Desplazarse con la barra de scroll principal desde el bloque inicial "¿Cómo empezar?" hasta la sección "6. Realizar predicciones" y revisar la barra de estado inferior.
    Resultado esperado: todos los botones, tablas, selectores, etiquetas, área de descripción y barra de estado se reorganizan automáticamente sin solaparse ni quedar cortados, y se puede interactuar con todos ellos dentro de `1366 × 768` píxeles.

CP-26. Flujo completo de extremo a extremo (dataset → modelo → guardado → carga → predicción)
    Historia: ##
    Objetivo: comprobar de principio a fin el ciclo de vida completo de un modelo desde la carga del dataset con nulos hasta la predicción tras recargarlo desde disco.
    Precondiciones: la aplicación está recién abierta sin ningún archivo ni modelo cargado.
    Datos de prueba: `data/housing.csv`; entradas: `median_income`, `total_bedrooms`; salida: `median_house_value`; `% Test = 20`; `Semilla = 42`; estrategia de nulos: `Rellenar con la mediana`; descripción: `Modelo completo validado pre-release`; archivo destino: `data/modelo_flujo_completo.json`; entrada de predicción: `median_income = 4.2`, `total_bedrooms = 350`.
    Pasos:
     1. En "1. Cargar datos", pulsar " Cargar Dataset", seleccionar `data/housing.csv`, pulsar "Abrir" y cerrar el aviso de confirmación con "OK".
     2. En "2. Seleccionar columnas", elegir `median_house_value` en "Columna de salida (Target):", marcar `median_income` y `total_bedrooms` en "Columnas de entrada (Features):" y pulsar " Confirmar Selección" (confirmar con "OK").
     3. En "3. Separar datos (Train / Test)", comprobar `% Test = 20` y `Semilla = 42`, pulsar " Separar Datos" y confirmar con "OK".
     4. En "4. Preprocesar (Valores Nulos)", comprobar que se detectan 207 valores inexistentes en `total_bedrooms`, elegir `"Rellenar con la mediana"` y pulsar " Aplicar Preprocesado" (confirmar con "OK").
     5. En "5. Crear y evaluar modelo", pulsar " Crear Modelo" (confirmar con "OK") y anotar la fórmula y las 4 métricas.
     6. En "Descripción (opcional):", escribir `Modelo completo validado pre-release`.
     7. Pulsar " Guardar modelo", guardar como `data/modelo_flujo_completo.json` y confirmar con "OK".
     8. En "6. Realizar predicciones", introducir `4.2` en `median_income:` y `350` en `total_bedrooms:`, pulsar " Realizar predicción" y anotar el valor predicho.
     9. Cerrar completamente la aplicación y volver a abrirla con `uv run python -m src.gui_carga`.
     10. Pulsar " Cargar modelo guardado", seleccionar `data/modelo_flujo_completo.json` y confirmar con "OK".
     11. En "6. Realizar predicciones", introducir de nuevo `4.2` en `median_income:` y `350` en `total_bedrooms:` y pulsar " Realizar predicción".
    Resultado esperado:
      Cada paso se habilita solo tras completar el anterior y finaliza sin errores.
      Al recargar `modelo_flujo_completo.json` en una sesión nueva, la fórmula, las 4 métricas y la descripción (`Modelo completo validado pre-release`) coinciden exactamente con las anotadas en los pasos 5 y 6.
      El valor predicho en el paso 11 con el modelo cargado es idéntico al valor predicho en el paso 8 con el modelo recién creado.