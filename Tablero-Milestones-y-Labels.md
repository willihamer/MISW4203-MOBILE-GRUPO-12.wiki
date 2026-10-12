# 🗂️ Tablero, milestones y labels

**Tablero:** [Vinilos Móvil - Grupo 12 (GitHub Projects)](https://github.com/users/willihamer/projects/5)

## Columnas del tablero

| Columna | Una tarjeta está aquí cuando… |
| :--- | :--- |
| `TO-DO` | La tarea está planeada para el sprint y nadie ha empezado. |
| `Diseño` | Se está definiendo la solución (mockup, modelo, contrato con la API). |
| `Implementación` | Hay una rama `feature/*` con trabajo en curso. |
| `Integración` | Hay un PR abierto hacia `develop` esperando revisión. |
| `Pruebas` | El PR se integró y se están corriendo las pruebas E2E en dispositivos. |
| `Done` | Cumple la [definición de terminado](Equipo-y-Acuerdos#-definición-de-terminado-dod). |

## Milestones

> Fechas tentativas, calculadas asumiendo que la semana 1 cerró el domingo 11 de octubre de 2026. **Confirmar con el calendario de Coursera.**

| Milestone | Inicio | Cierre (11:59 p. m. GMT-5) | Alcance |
| :--- | :--- | :--- | :--- |
| Inception | lun. 5 oct. 2026 | dom. 18 oct. 2026 | `IN-01`…`IN-05`: prototipo, GitFlow, wiki, retroalimentación y gestión del backlog |
| Sprint 1 | lun. 19 oct. 2026 | dom. 1 nov. 2026 | TR-01…TR-06, TR-10, TR-19, HU01, HU02 (con su diseño) |
| Sprint 2 | lun. 2 nov. 2026 | dom. 15 nov. 2026 | TR-14, TR-20, HU03, HU04, HU05 (con su diseño) |
| Sprint 3 | lun. 16 nov. 2026 | dom. 29 nov. 2026 | TR-18, TR-22, HU06, HU07, HU08 (con su diseño) |

## Labels

| Grupo | Labels | Uso |
| :--- | :--- | :--- |
| Historia | `HU01` … `HU08` | A qué historia pertenece la tarea |
| Tipo | `diseño`, `desarrollo`, `pruebas`, `documentación`, `bug`, `transversal` | Naturaleza del trabajo |
| Capa | `red`, `repositorio`, `viewmodel`, `vista` | Capa de la arquitectura MVVM afectada |
| Prioridad | `prioridad-alta`, `prioridad-media`, `prioridad-baja` | Orden de atención dentro del sprint |
| Seguimiento | `feedback-uniandes` | Ajustes pedidos en la retroalimentación del curso |

## Convenciones de issues

- **Título:** `[HU01-02] Modelo Album y servicio GET /albums` (el código de tarea viene del [backlog](Backlog-de-Producto)).
- **Obligatorio:** responsable, milestone, al menos un label de historia y uno de tipo.
- **Descripción:** qué se hace, criterio de terminado y enlace a la HU.
- **Rama:** `feature/HU01-catalogo-albumes`; el PR cierra el issue con `Closes #<n>`.
