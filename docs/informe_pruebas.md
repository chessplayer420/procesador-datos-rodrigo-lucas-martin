# Informe de Pruebas Funcionales (#29)

## Información general y requisitos previos

* **Historia de usuario:** #29 — Creación y ejecución de un plan de pruebas funcionales antes de la release
* **Plan de pruebas de referencia:** [`docs/plan_pruebas.md`](plan_pruebas.md)
* **Rama evaluada:** `dev` (con todas las historias de la release final fusionadas)
* **Pruebas automatizadas previas (`uv run pytest`):**
  * **1ª ejecución:** `152` pruebas ejecutadas, `152` correctas, `0` fallidas — Fecha: `2026-11-29`
* **Comando de arranque utilizado:** `uv run python -m src.gui_carga`
* **Regla de ejecución cruzada aplicada:** Debido a la indisponibilidad de un miembro del grupo por un fallo en su ordenador, se han tenido que evaluar pruebas que ha realizado uno mismo.


## Registro de las ejecuciones

| ID | Caso de prueba | Ejecutado por | Fecha | Resultado obtenido |

| **CP-01** | Carga de dataset válido en formato CSV y visualización fluida | `Rodrigo` | `2026-11-29` | `Correcto ` |
| **CP-02** | Carga de dataset válido en formato Excel | `Rodrigo` | `2026-11-29` | `Correcto ` |
| **CP-03** | Carga de dataset válido desde base de datos SQLite | `Rodrigo` | `2026-11-29` | `Correcto ` |
| **CP-04** | Intento de carga de un archivo CSV vacío | `Rodrigo` | `2026-11-29` | `Correcto ` |
| **CP-05** | Selección válida de columnas de entrada y salida | `Rodrigo` | `2026-11-29` | `Correcto ` |
| **CP-06** | Error al seleccionar una columna no numérica | `Rodrigo` | `2026-11-29` | `Correcto ` |
| **CP-07** | Separación válida en entrenamiento y test con valores por defecto | `Rodrigo` | `2026-11-29` | `Correcto ` |
| **CP-08** | Separación con valores límite válidos en el porcentaje de test (1 y 99) | `Rodrigo` | `2026-11-29` | `Correcto ` |
| **CP-09** | Separación con valores límite no válidos en el porcentaje de test (0 y 100) | `Rodrigo` | `2026-11-29` | `Correcto ` |
| **CP-10** | Preprocesado de valores inexistentes: eliminación de filas | `Rodrigo` | `2026-11-29` | `Correcto ` |
| **CP-11** | Preprocesado de valores inexistentes: rellenar con la media | `Rodrigo` | `2026-11-29` | `Correcto ` |
| **CP-12** | Preprocesado de valores inexistentes: rellenar con la mediana | `Rodrigo` | `2026-11-29` | `Correcto ` |
| **CP-13** | Preprocesado de valores inexistentes: rellenar con valor constante | `Rodrigo` | `2026-11-29` | `Correcto ` |
| **CP-14** | Creación y evaluación de un modelo de regresión lineal simple | `Rodrigo` | `2026-11-29` | `Correcto ` |
| **CP-15** | Creación y evaluación de un modelo de regresión lineal múltiple | `Rodrigo` | `2026-11-29` | `Correcto ` |
| **CP-16** | Escritura de descripción multilínea y reinicio al crear un nuevo modelo | `Rodrigo` | `2026-11-29` | `Correcto ` |
| **CP-17** | Guardado del modelo con descripción, extensión automática y ruta especial | `Rodrigo` | `2026-11-29` | `Correcto ` |
| **CP-18** | Guardado con descripción vacía, cancelación y sobrescritura | `Rodrigo` | `2026-11-29` | `Correcto ` |
| **CP-19** | Carga de un modelo guardado desde disco | `Rodrigo` | `2026-11-29` | `Correcto ` |
| **CP-20** | Modificación de la descripción en un modelo cargado y persistencia | `Rodrigo` | `2026-11-29` | `Correcto ` |
| **CP-21** | Intento de carga de un archivo de modelo JSON corrupto o incompleto | `Rodrigo` | `2026-11-29` | `Correcto ` |
| **CP-22** | Predicción válida con un modelo recién creado (punto y coma decimal) | `Rodrigo` | `2026-11-29` | `Correcto ` |
| **CP-23** | Predicción con un modelo cargado desde disco y valor límite cero | `Rodrigo` | `2026-11-29` | `Correcto ` |
| **CP-24** | Predicción con valores no válidos (campo vacío y texto no numérico) | `Rodrigo` | `2026-11-29` | `Correcto ` |
| **CP-25** | Distribución de la ventana y redimensionamiento en resolución 1366 × 768 | `Rodrigo` | `2026-11-29` | `Correcto ` |
| **CP-26** | Flujo completo de extremo a extremo | `Rodrigo` | `2026-11-29` | `Correcto ` |


## Errores encontrados, gestión de correcciones y posibles adiciones al proyecto
No se han encontrado errores a lo largo de la ejecución de las pruebas. Una posble mejora en la experiencia del usuario seria implementar un botñon de selección de todas las columnas de entrada, y uno
que desmarque todas las columnas.


## Valoración final para la release

- [x] Todas las pruebas automatizadas (`uv run pytest`) pasan en `dev` y en GitHub Actions.
- [x] Todos los casos del plan de pruebas (`CP-01` a `CP-26`) se han ejecutado de forma cruzada por el equipo.
- [] Todos los casos de prueba están en estado **Correcto** (o los fallos restantes están documentados como **limitaciones conocidas** en este informe y en el `README.md`).
- [x] **Veredicto:** La versión actual de la rama `dev` es **APTA** para generar la release final.