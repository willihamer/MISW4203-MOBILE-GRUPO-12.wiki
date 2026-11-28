# Acta de reunión de la semana 8

| Campo | Detalle |
| :--- | :--- |
| Proyecto | Vinilos móvil - MISW4203 - Grupo 12 |
| Fecha | Miércoles 25 de noviembre de 2026, 8:00 p. m. (GMT-5) |
| Modalidad | Reunión virtual en Google Meet (sesión transcrita, sin grabación) |
| Etapa | Sprint 3, semana 8 - cierre del proyecto |
| Asistentes | Diego Alejandro Buitrago Quintero; Guerel García Quispe; Juan Diego Bolaños Peña; William Hamer Patarroyo |

**Objetivo:** revisar el estado de HU09 a HU12, repartir las tareas transversales pendientes y ordenar el trabajo hasta la entrega final del sábado 28 de noviembre.

**Resultado:** las **12 historias de usuario** están desarrolladas: HU09 a HU12 quedaron integradas en `develop` y sus tareas cerradas en el tablero. Solo quedan tareas transversales, que se repartieron así:
- **Guerel:** repetir la revisión de accesibilidad con HU10 a HU12 y completar la arquitectura.
- **Diego:** revisar las pruebas E2E que fallaban, verificar si el Robo test es distinto de *monkey* y cerrar la wiki del sprint.
- **Juan Diego:** corregir los defectos, ejecutar *monkey*, publicar el release con el APK y perfilar la app en dispositivos físicos.

## 1. Integrantes del equipo

| # | Nombre completo | GitHub |
| :---: | :--- | :--- |
| 1 | Diego Alejandro Buitrago Quintero | [@diegobuit](https://github.com/diegobuit) |
| 2 | Guerel García Quispe | [@guerelgq](https://github.com/guerelgq) |
| 3 | Juan Diego Bolaños Peña | [@juandiego-uniandes](https://github.com/juandiego-uniandes) |
| 4 | William Hamer Patarroyo | [@willihamer](https://github.com/willihamer) |

**Evidencia de la sesión:** transcripción de Google Meet con los cuatro integrantes. La sesión no se grabó ni tiene capturas de pantalla.

## 2. Desarrollo de la reunión y participación

| Integrante | Aporte a la reunión |
| :--- | :--- |
| Juan Diego Bolaños | Condujo la reunión con el [tablero](https://github.com/users/willihamer/projects/5). Revisó con cada integrante el estado de su historia y confirmó la HU10 cerrada. Recorrió la lista de pendientes para la entrega y propuso el orden de trabajo de la sección 4. Se asignó el defecto [#119](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/119), además de los defectos, *monkey*, el release y el perfilamiento que ya tenía. |
| Guerel García | Confirmó que terminó la HU09 y la revisión de accesibilidad de HU01 a HU09. Propuso repetir la revisión con HU10 a HU12 cuando el equipo le avise que el código está listo. Asumió las filas de HU06 a HU09 en la tabla de arquitectura y los diagramas UML de HU09 a HU12. |
| Hamer Patarroyo | Confirmó que la HU11 quedó terminada e integrada, con sus tareas cerradas. Estuvo de acuerdo en que Diego revisara la tarea de corregir la prueba de HU11 antes de reportarla como defecto. |
| Diego Buitrago | Confirmó la HU12 integrada en `develop`. Asumió estas tareas: <ul><li>revisar las tareas de corregir las pruebas E2E y la prueba de HU11, por si las marcó alguna herramienta;</li><li>verificar si la exploración sistemática con Robo test es distinta de *monkey*;</li><li>preparar el informe consolidado de resultados;</li><li>publicar la velocidad, la retrospectiva y la retroalimentación del Sprint 3.</li></ul>Aclaró que la retroalimentación del avance de la semana 7 aún no está publicada. |

## 3. Estado de las historias del Sprint 3

| ID | Historia | Responsable | Integración | Estado |
| :---: | :--- | :--- | :--- | :--- |
| HU09 | Comentar un álbum | Guerel García | [PR #127](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/127) | Terminada. Tareas #95 a #100 cerradas. |
| HU10 | Agregar artistas favoritos | Juan Diego Bolaños | [PR #130](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/130) | Terminada. Tareas #101 a #106 cerradas. Ya se aplicaron los criterios de accesibilidad del sprint. |
| HU11 | Agregar álbum a coleccionista | Hamer Patarroyo | [PR #129](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/129) | Terminada. Tareas #107 a #112 cerradas. |
| HU12 | Agregar músicos a una banda | Diego Buitrago | [PR #131](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/131) | Terminada. Tareas #113 a #118 cerradas. |

Con esto quedan completas las 12 historias del [backlog](Backlog-de-Producto). Cada historia tiene su diseño en [Diseño por historia](Diseno-por-Historia) y su inventario de pruebas en [Sprint 3 § Artefactos de prueba](Sprint-3#artefactos-de-prueba).

## 4. Tareas transversales para la entrega final

Se acordó este orden de trabajo:
1. Revisar las tareas de corrección de las pruebas E2E.
2. Corregir los defectos.
3. Ejecutar *monkey*.
4. Publicar el release del Sprint 3 con el APK.
5. Perfilar ese APK en dispositivos físicos.

En paralelo avanzan la accesibilidad, la arquitectura y el cierre de la wiki.

| Frente | Qué se hace | Responsable |
| :--- | :--- | :--- |
| Pruebas E2E | Revisar las tareas «Corregir pruebas E2E» y «Corregir la prueba de HU11 agregaYApareceEnLaColeccion y registrarla como bug». Determinar si son defectos de la app o de las pruebas, y registrar como issue `bug` los que sean de la app. | Diego |
| Defectos | Verificar, corregir y cerrar los defectos abiertos: los visuales vistos en dispositivos físicos ([#123 a #126](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=is%3Aissue+label%3Abug)) y la duración de un track ([#119](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/119)). | Juan Diego |
| Pruebas de reconocimiento aleatorias | Ejecutar *monkey* con las 12 historias integradas y documentar los resultados en la wiki. | Juan Diego |
| Exploración sistemática | Verificar si el Robo test es distinto de *monkey*. Si es lo mismo, se quita la tarea. | Diego |
| Accesibilidad | Repetir la revisión con HU10 a HU12 antes del release. | Guerel |
| Arquitectura | Filas de HU06 a HU09 en la tabla de [Diseño de arquitectura](Dise%C3%B1o-de-Arquitectura) y diagramas UML de HU09 a HU12. | Guerel |
| Release del Sprint 3 | Release en `main` con el APK ([TR-18](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/48)), después de los defectos y *monkey*. | Juan Diego |
| Perfilamiento y desempeño | Perfilar el APK del release con Android Studio Profiler en tres dispositivos físicos, como en el [Sprint 2](Perfilamiento-Sprint-2). Recorrer de HU01 a HU12, comprobar que la app no se bloquee y registrar las métricas de CPU y memoria para su análisis. | Juan Diego |
| Cierre de la wiki | Informe consolidado de resultados, velocidad, reflexión de la estimación y retrospectiva ([TR-22](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/70)), y retroalimentación del Sprint 3 cuando el curso la publique. | Diego |

**Retroalimentación del curso.** Del Sprint 2 ya se conoce la nota. Falta la retroalimentación del avance de la semana 7, que el curso suele publicar el miércoles o el jueves. Diego espera que sea baja, porque en esa semana había poco avance visible. Cuando salga, Diego la analiza y la publica en [Sprint 3 § Retroalimentación](Sprint-3#retroalimentacion).

## 5. Fechas de cierre

| Fecha | Qué se cierra |
| :--- | :--- |
| Viernes 27 de noviembre, en la noche | Perfilamiento en dispositivos físicos con el APK del release. |
| Viernes 27 o sábado 28 de noviembre | Gráfica de velocidad y retrospectiva del Sprint 3 en la wiki, con el tablero ya cerrado. |
| Sábado 28 de noviembre, 11:59 p. m. | Entrega de la iteración 3 (entrega final), con la reunión del equipo de la semana 8. |
| Habilitado desde esta semana | Examen final del curso, que es individual. La encuesta de cierre ya está enviada. |

## 6. Decisiones y acuerdos

1. **Desarrollo cerrado.** Las 12 historias están integradas. Desde ahora solo se trabaja en tareas transversales y en la corrección de defectos.
2. **Orden de trabajo.** Primero se revisan las pruebas E2E, luego se corrigen los defectos y se ejecuta *monkey*. Después sale el release con el APK y, con ese APK, se perfila en dispositivos físicos.
3. **Una falla de prueba no es un defecto hasta revisarla.** Diego revisa cada prueba E2E que falla. Solo se registra como issue `bug` si es un defecto de la app.
4. **Accesibilidad antes del release.** Guerel repite la revisión con HU10 a HU12 para que el release cumpla los criterios en las 12 historias.
5. **Perfilamiento como en el Sprint 2.** Se hace en tres dispositivos físicos, recorriendo de HU01 a HU12, y su análisis es el de CPU y memoria del Sprint 3.
6. **Tablero al día para la velocidad.** Juan Diego cierra los defectos y mueve las tareas transversales a *Done* para que la gráfica de velocidad no muestre issues pendientes.
7. **Juan Diego responde por todos los defectos.** El [#119](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/119), que reportó Diego, queda asignado a él.

## 7. Seguimiento y tareas asignadas

| Responsable | Compromiso | Estado al 25 de noviembre (cierre del día) |
| :--- | :--- | :--- |
| Diego Buitrago | Revisar las tareas de corrección de las pruebas E2E y de la prueba de HU11 | Hecho. Cuatro escenarios fallaban en `develop`: dos eran defectos de la app y dos, problemas de las pruebas. Los defectos se registraron como [#132](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/132) y [#133](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/133) y se corrigieron en el [PR #134](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/134): 86 de 86 escenarios en API 21 y API 37. Están documentados en [Reportes de defectos del Sprint 3](Reportes-de-Defectos-Sprint-3). |
| Diego Buitrago | Verificar si la exploración sistemática es distinta de *monkey* | Sí es distinta: es el Robo test de Firebase Test Lab, definido en la [estrategia de pruebas](Estrategia-de-Pruebas-Sprint-3#72-exploración-sistemática-robo-test). Falta ejecutarlo. |
| Diego Buitrago | Informe consolidado de resultados del Sprint 3 | Por hacer. |
| Diego Buitrago | Velocidad, reflexión y retrospectiva del Sprint 3 ([TR-22](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/70)) | Viernes 27 o sábado 28 de noviembre. |
| Diego Buitrago | Analizar y publicar la retroalimentación del Sprint 3 | Cuando el curso la publique. |
| Guerel García | Repetir la revisión de accesibilidad con HU10 a HU12 | Antes del release. |
| Guerel García | Filas de HU06 a HU09 en la arquitectura y diagramas UML de HU09 a HU12 | Por hacer. |
| Juan Diego Bolaños | Corregir y cerrar los defectos [#119](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/119) y [#123 a #126](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=is%3Aissue+label%3Abug) | Abiertos y asignados. |
| Juan Diego Bolaños | Ejecutar *monkey* y documentar los resultados en la wiki | Por hacer, con las 12 historias ya integradas. |
| Juan Diego Bolaños | Release del Sprint 3 en `main` con el APK ([TR-18](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/48)) | Después de los defectos y *monkey*. |
| Juan Diego Bolaños | Perfilamiento en tres dispositivos físicos, de HU01 a HU12 | Viernes 27 de noviembre, en la noche. |
| Juan Diego Bolaños | Cerrar los defectos y las tareas transversales en el tablero | Al terminar cada una. |
| Juan Diego Bolaños | Acta de la semana 8 en la wiki | Esta acta. |
| Hamer Patarroyo | Revisión con Lint y de los PR del equipo | Permanente. |
| Todos | Examen final del curso | Individual. |

**Actualización al 27 de noviembre:**

| Responsable | Compromiso | Estado |
| :--- | :--- | :--- |
| Juan Diego Bolaños | Corregir y cerrar los defectos #119 y #123 a #126 | Hecho: [PR #135](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/135), con la [verificación de antes y después](Reportes-de-Defectos-Sprint-3#2-defectos-del-sprint-2-corregidos-y-verificados). |
| Juan Diego Bolaños | Ejecutar *monkey* y documentar los resultados | Hecho: seis semillas en el emulador API 37 y en el Huawei Y9 2019. Encontró el cierre [#136](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/136), corregido en el [PR #137](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/137). [Resultados](Resultados-de-Pruebas-Sprint-3#monkey). |
| Juan Diego Bolaños | Release del Sprint 3 en `main` con el APK | Hecho: [release v3.0.0](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/releases/tag/v3.0.0), con los PR #138 y #139. [TR-18](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/48) cerrado. |
| Juan Diego Bolaños | Perfilamiento en tres dispositivos físicos, de HU01 a HU12 | Hecho: [Perfilamiento del Sprint 3](Perfilamiento-Sprint-3) en Huawei Y9 2019, Honor X5d y Moto g41. |
| Juan Diego Bolaños | Cerrar los defectos y las tareas transversales en el tablero | Hecho: #119, #123 a #126, #136 y TR-18 en *Done*. |
| Diego Buitrago | Velocidad, reflexión y retrospectiva del Sprint 3 ([TR-22](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/70)) | Pendiente. |
| Guerel García | Revisión de accesibilidad de HU10 a HU12, y arquitectura de HU06 a HU09 con los diagramas de HU09 a HU12 | Pendiente. |

## 8. Documentos relacionados

- [Sprint 3](Sprint-3)
- [Acta de semana 7](Acta-Semana-7)
- [Estrategia de pruebas del Sprint 3](Estrategia-de-Pruebas-Sprint-3)
- [Reportes de defectos del Sprint 3](Reportes-de-Defectos-Sprint-3)
- [Accesibilidad del Sprint 3](Accesibilidad-Sprint-3)
- [Perfilamiento del Sprint 2](Perfilamiento-Sprint-2)
- [Backlog de producto](Backlog-de-Producto)
