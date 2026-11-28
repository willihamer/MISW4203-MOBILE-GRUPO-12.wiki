# 🚀 Sprint 3 (semanas 7-8)

**Objetivo:** HU09 a HU12 (12 HU acumuladas), más análisis de desempeño, accesibilidad y pruebas de reconocimiento.

**Peso en la nota:** 25 % · **Milestone:** Sprint 3 · **Detalle de tareas:** [Backlog de producto](Backlog-de-Producto)

**Backlog del equipo en GitHub:** [Tablero del proyecto](https://github.com/users/willihamer/projects/5) · [Milestone Sprint 3 (issues del sprint)](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/milestone/4)

## Historias de usuario

HU06 a HU08 se adelantaron al [Sprint 2](Sprint-2#historias-de-usuario). El Sprint 3 continúa con las historias del coleccionista; los criterios de aceptación están en el [backlog de producto](Backlog-de-Producto#hu09---comentar-un-álbum).

| ID | Historia | Puntos | Responsable | Tareas |
| :---: | :--- | :---: | :--- | :--- |
| HU09 | Comentar un álbum | 5 | Guerel García | [#95 a #100](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=is%3Aissue+label%3AHU09) |
| HU10 | Agregar artistas favoritos | 3 | Juan Diego Bolaños | [#101 a #106](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=is%3Aissue+label%3AHU10) |
| HU11 | Agregar álbum a coleccionista | 5 | Hamer Patarroyo | [#107 a #112](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=is%3Aissue+label%3AHU11) |
| HU12 | Agregar músicos a una banda | 3 | Diego Buitrago | [#113 a #118](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=is%3Aissue+label%3AHU12) |
| | **Total** | **16** | | |

<a id="diseno-de-ui"></a>

## Diseño de UI

Las pantallas de HU09 a HU12 se diseñan en la primera tarea de cada historia (HU09-01, HU10-01, HU11-01 y HU12-01) y se agregan a [Diseño por historia](Diseno-por-Historia) ([HU09](Diseno-por-Historia#hu09) · [HU10](Diseno-por-Historia#hu10) · [HU11](Diseno-por-Historia#hu11) · [HU12](Diseno-por-Historia#hu12)), siguiendo los componentes del [prototipo general](Prototipo-UX-UI).

<a id="arquitectura"></a>

## Arquitectura

El [diseño de arquitectura](Dise%C3%B1o-de-Arquitectura) documenta MVVM, Repository por interfaz y Service Adapter con sus diagramas, y relaciona cada historia con su pantalla, ViewModel, repositorio y recurso de red. La [trazabilidad de arquitectura](Trazabilidad-de-Arquitectura) vincula los diagramas con el código.

<a id="estrategia-de-pruebas"></a>

## Estrategia de pruebas

La estrategia de la entrega final mantiene la de los sprints anteriores (**pruebas E2E manuales y automatizadas con Espresso**) y cubre las **doce historias, de HU01 a HU12**. Suma las **pruebas de reconocimiento** (aleatorias y de exploración sistemática), la **revisión de accesibilidad** y el **análisis de desempeño de todas las historias**. Está documentada en **[Estrategia de pruebas del Sprint 3](Estrategia-de-Pruebas-Sprint-3)**:

| Componente | Dónde verlo |
| :--- | :--- |
| Aplicación bajo pruebas, funcionalidades core de HU01 a HU12, diagramas y modelos | [1. Aplicación bajo pruebas](Estrategia-de-Pruebas-Sprint-3#1-aplicación-bajo-pruebas) |
| Objetivos SMART, duración, fases, jornada, recursos y presupuesto | [2. Contexto](Estrategia-de-Pruebas-Sprint-3#2-contexto-de-la-estrategia-de-pruebas) |
| Técnicas, niveles y tipos de prueba | [3. TNT](Estrategia-de-Pruebas-Sprint-3#3-tnt-técnicas-niveles-y-tipos-de-pruebas) |
| Distribución de esfuerzo y cronograma | [4. Distribución de esfuerzo](Estrategia-de-Pruebas-Sprint-3#4-distribución-de-esfuerzo) |
| Entorno, matriz de dispositivos, inventario de 90 escenarios E2E, casos manuales y trazabilidad con los criterios de aceptación | [5. Diseño de las pruebas E2E](Estrategia-de-Pruebas-Sprint-3#5-diseño-de-las-pruebas-e2e) |
| Convenciones y ejecución con Espresso | [6. Implementación con Espresso](Estrategia-de-Pruebas-Sprint-3#6-implementación-con-espresso) |
| Pruebas de reconocimiento aleatorias (Monkey) y de exploración sistemática (Robo test) | [7. Pruebas de reconocimiento](Estrategia-de-Pruebas-Sprint-3#7-pruebas-de-reconocimiento) |
| Revisión de accesibilidad con Accessibility Scanner y TalkBack | [8. Revisión de accesibilidad](Estrategia-de-Pruebas-Sprint-3#8-revisión-de-accesibilidad) |
| Análisis de desempeño de las doce historias | [9. Análisis de desempeño](Estrategia-de-Pruebas-Sprint-3#9-análisis-de-desempeño) |
| Reporte de defectos como issues y reporte de resultados | [10. Defectos y resultados](Estrategia-de-Pruebas-Sprint-3#10-gestión-de-defectos-y-reporte-de-resultados) |
| Riesgos y supuestos | [11. Riesgos](Estrategia-de-Pruebas-Sprint-3#11-riesgos-y-supuestos) |

<a id="artefactos-de-prueba"></a>

## Artefactos de prueba

- [Accesibilidad de HU01 a HU09: diagnóstico, correcciones y evidencias en API 37](Accesibilidad-Sprint-3).
- [Inventario y pruebas de HU10 — Agregar artistas favoritos](Pruebas-HU10).
- [Inventario y pruebas de HU11 — Agregar álbum a coleccionista](Pruebas-HU11).
- [Inventario y pruebas de HU12 — Agregar músicos a una banda](Pruebas-HU12).
- [Inventario consolidado de HU01 a HU12: 90 escenarios E2E en 14 clases](Estrategia-de-Pruebas-Sprint-3#53-inventario-de-escenarios-automatizados), con su [trazabilidad](Estrategia-de-Pruebas-Sprint-3#55-trazabilidad-con-los-criterios-de-aceptación).
- [Scripts de Espresso](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/tree/develop/app/src/androidTest/java/co/edu/uniandes/vinilos) y [pruebas unitarias](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/tree/develop/app/src/test/java/co/edu/uniandes/vinilos).
- [Reportes de defectos del Sprint 3](Reportes-de-Defectos-Sprint-3): los encontrados con Espresso y con Monkey, y los del Sprint 2 corregidos con su antes y después.
- [Resultados de pruebas del Sprint 3](Resultados-de-Pruebas-Sprint-3): Espresso (86 de 86 en API 21 y API 37, y 90 de 90 en la regresión del release en API 37), exploración sistemática con Robo test y Monkey.
- [Defectos reportados como issues](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=label%3Abug).
- [Perfilamiento del Sprint 3](Perfilamiento-Sprint-3) en tres teléfonos físicos con el APK del release.

<a id="desempeno"></a>

## Desempeño y accesibilidad

La entrega final pide, para todas las historias, buenas prácticas de memoria, para evitar ANR y de accesibilidad, microoptimizaciones, perfilamiento y análisis de accesibilidad.

| Criterio de evaluación | Puntos | Dónde verlo |
| :--- | :---: | :--- |
| La wiki incluye un detalle de las micro-optimizaciones realizadas | 2 | [Microoptimizaciones del Sprint 3](Microoptimizaciones-Sprint-3): diseño de la app, Lint, capítulo 12 y lo nuevo de HU09 a HU12, con los avisos antes y después |
| La wiki incluye descripción de las buenas prácticas usadas para mejorar consumo de memoria, evitar ANRs y mejorar accesibilidad | 2 | [Buenas prácticas del Sprint 3](Buenas-Practicas-Sprint-3): [memoria](Buenas-Practicas-Sprint-3#1-memoria), [ANR](Buenas-Practicas-Sprint-3#2-anr) y [accesibilidad](Buenas-Practicas-Sprint-3#3-accesibilidad) |
| La wiki incluye un reporte del perfilamiento de la app | 2 | [Perfilamiento del Sprint 3](Perfilamiento-Sprint-3) de las doce historias con el APK v3.0.0 en tres dispositivos físicos, la comparación con el [Sprint 2](Perfilamiento-Sprint-2) y el procedimiento para todas las historias en la [estrategia de pruebas](Estrategia-de-Pruebas-Sprint-3#9-análisis-de-desempeño) |
| La wiki incluye un reporte del análisis de accesibilidad de la app | 2 | [Accesibilidad del Sprint 3](Accesibilidad-Sprint-3): Accessibility Scanner, TalkBack, correcciones y evidencias |
| La aplicación evidencia el uso de micro-optimizaciones | 5 | [Microoptimizaciones del Sprint 3](Microoptimizaciones-Sprint-3) |
| La aplicación evidencia el uso de buenas prácticas para consumo de memoria, para evitar ANRs y para accesibilidad | 6 + 6 + 8 | [Buenas prácticas del Sprint 3](Buenas-Practicas-Sprint-3), con la ubicación de cada práctica en el código |

## Entregables

| Entregable | Enlace |
| :--- | :--- |
| APK listo para instalar | [`vinilos-debug.apk` del release v3.0.0](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/releases/tag/v3.0.0), con su SHA-256 |
| README con setup y dependencias | [README](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12#readme) |
| Documentos de diseño y arquitectura | [Diseño de arquitectura](Dise%C3%B1o-de-Arquitectura) · [Diseño por historia](Diseno-por-Historia) |
| Estrategia de pruebas | [Estrategia de pruebas del Sprint 3](Estrategia-de-Pruebas-Sprint-3) |
| Inventario de pruebas | [Inventario consolidado](Estrategia-de-Pruebas-Sprint-3#53-inventario-de-escenarios-automatizados) · [HU05](Pruebas-HU05) · [HU10](Pruebas-HU10) · [HU11](Pruebas-HU11) · [HU12](Pruebas-HU12) |
| Scripts de prueba | [`HU10AddFavoriteArtistTest`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/blob/develop/app/src/androidTest/java/co/edu/uniandes/vinilos/HU10AddFavoriteArtistTest.kt) · [`HU11AddCollectorAlbumTest`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/blob/develop/app/src/androidTest/java/co/edu/uniandes/vinilos/HU11AddCollectorAlbumTest.kt) · [`HU12AddBandMemberTest`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/blob/develop/app/src/androidTest/java/co/edu/uniandes/vinilos/HU12AddBandMemberTest.kt) · [todas las clases](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/tree/develop/app/src/androidTest/java/co/edu/uniandes/vinilos) |
| Reportes de defectos | [Reportes de defectos del Sprint 3](Reportes-de-Defectos-Sprint-3) · [Issues con label `bug`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=label%3Abug) |
| Pruebas de reconocimiento aleatorias | [Resultados de pruebas § Monkey](Resultados-de-Pruebas-Sprint-3#monkey): seis semillas en el emulador API 37 y en el Huawei Y9 2019, y el defecto [#136](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/136) que encontró |
| Pruebas de exploración sistemática | [Resultados de pruebas § Robo test](Resultados-de-Pruebas-Sprint-3#robo) |
| Revisión de accesibilidad | [Informe y evidencias de HU01 a HU09](Accesibilidad-Sprint-3) |
| Análisis de desempeño: CPU y memoria | [Perfilamiento del Sprint 3](Perfilamiento-Sprint-3): doce historias en Huawei Y9 2019, Honor X5d y Moto g41 |

## Reuniones

| Semana | Evidencia (acta o video) |
| :---: | :--- |
| 7 | [Acta semana 7](Acta-Semana-7) |
| 8 | [Acta semana 8](Acta-Semana-8) |

<a id="retroalimentacion"></a>

## 💬 Retroalimentación de Uniandes

Retroalimentación del avance del Sprint 3. **Resultado del avance: 94 / 100.**

| Dimensión | Puntos | Comentario del tutor |
| :--- | :---: | :--- |
| Prácticas ágiles | 5 / 8 | *Van por buen camino!* Repositorio accesible, código en la rama principal y retrospectiva con la nota completa. Faltaban el APK y el release etiquetado, y había evidencia de la reunión de una sola semana. |
| Documentación | 12 / 12 | *Muy bien!* Diseño arquitectónico, estrategia de pruebas, reflexión de la estimación, gráfica de velocidad, microoptimizaciones, buenas prácticas, perfilamiento y accesibilidad con la nota completa. |
| Diseño y construcción | 48 / 48 | *Muy bien!* Diagramas UML, coherencia con el código, MVVM, Repository y Service Adapter, microoptimizaciones, memoria, ANR, accesibilidad, consumo de la API y README con la nota completa. |
| Calidad | 29 / 32 | *Muy bien!* "El nivel código del TNT no existe, tiene otro nombre" y "no se ve el resultado de las pruebas de reconocimiento ni exploración sistemática". El resto, incluidas las historias, Android L, Espresso y Accessibility Scanner, con la nota completa. |

**Causa principal:** en la fecha de revisión todavía no estaban el release del Sprint 3 con su APK ni el acta de la semana 8, y los resultados de las pruebas de reconocimiento no se habían publicado. Las observaciones del Sprint 2 sobre velocidad, microoptimizaciones, perfilamiento, memoria y diagramas quedaron resueltas: Documentación y Diseño y construcción obtuvieron la nota completa.

### Acciones frente a las observaciones

| Criterio | Puntos | Acción y evidencia | Responsable |
| :--- | :---: | :--- | :--- |
| El APK está disponible en el repositorio | 0 / 1 | ✅ [Release v3.0.0](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/releases/tag/v3.0.0) con `vinilos-debug.apk` y su SHA-256 ([TR-18](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/48)). | Juan Diego |
| La versión aparece etiquetada como release | 0 / 1 | ✅ Etiqueta [`v3.0.0`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/releases/tag/v3.0.0) sobre `main` (`f151e83`), marcada como *Latest* ([TR-18](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/48)). | Juan Diego |
| Evidencia de las reuniones de las semanas 7 y 8 | 1 / 2 | Actas de las [semana 7](Acta-Semana-7) y [semana 8](Acta-Semana-8), enlazadas en [Reuniones](#reuniones). | Juan Diego |
| La estrategia de pruebas es clara | 1 / 2 | En el [TNT](Estrategia-de-Pruebas-Sprint-3#3-tnt-técnicas-niveles-y-tipos-de-pruebas), el análisis estático con Android Lint pasa del nivel "Código" al nivel **Unidad**, el mismo de las pruebas unitarias. Los niveles del TNT quedan en unidad y sistema. | Diego |
| Resultados de E2E, reconocimiento y perfilamiento en el repositorio | 1 / 3 | [Resultados de pruebas del Sprint 3](Resultados-de-Pruebas-Sprint-3) en una sola página: [Espresso](Resultados-de-Pruebas-Sprint-3#espresso) con 86 de 86 escenarios en API 21 y API 37, [exploración sistemática con Robo test](Resultados-de-Pruebas-Sprint-3#robo) en Firebase Test Lab, [Monkey](Resultados-de-Pruebas-Sprint-3#monkey) con sus seis semillas y el [perfilamiento](Perfilamiento-Sprint-3) en tres teléfonos. | Diego y Juan Diego |

<a id="velocidad"></a>

## 📈 Velocidad del equipo

La gráfica de avance del tablero y la reflexión de la estimación del Sprint 3 se publican al cierre del sprint, con la misma estructura del [Sprint 1](Sprint-1#velocidad) y el [Sprint 2](Sprint-2#velocidad).

<a id="retrospectiva"></a>

## 🔁 Retrospectiva

| ¿Qué salió bien? | ¿Qué podemos mejorar? | Acciones para el siguiente sprint |
| :--- | :--- | :--- |
| | | |
