# Acta de reunión de la semana 5

| Campo | Detalle |
| :--- | :--- |
| Proyecto | Vinilos móvil - MISW4203 - Grupo 12 |
| Fecha | Miércoles 4 de noviembre de 2026, 8:00 p. m. (GMT-5) |
| Modalidad | Reunión virtual en Google Meet (sesión transcrita y con notas automáticas) |
| Etapa | Sprint 2, semana 5 - inicio del sprint |
| Asistentes | Diego Alejandro Buitrago Quintero; Guerel García Quispe; Juan Diego Bolaños Peña; William Hamer Patarroyo |

**Objetivo:** revisar los productos de la iteración de la semana 5, confirmar el cierre de las retrospectivas, asignar las historias de usuario y repartir la documentación del Sprint 2.

**Resultado:** las retrospectivas de Inception y del Sprint 1 están cerradas en la wiki desde el 31 de octubre, y el APK ya se genera automáticamente al publicar un release. El equipo acordó que cada integrante inicia su historia: HU05 Guerel, HU06 Juan Diego, HU07 Hamer y HU08 Diego. También acordó las microoptimizaciones y el perfilamiento que deben cumplir todas las historias, y repartió la documentación del sprint en la wiki.

## 1. Integrantes del equipo

| # | Nombre completo | GitHub |
| :---: | :--- | :--- |
| 1 | Diego Alejandro Buitrago Quintero | [@diegobuit](https://github.com/diegobuit) |
| 2 | Guerel García Quispe | [@guerelgq](https://github.com/guerelgq) |
| 3 | Juan Diego Bolaños Peña | [@juandiego-uniandes](https://github.com/juandiego-uniandes) |
| 4 | William Hamer Patarroyo | [@willihamer](https://github.com/willihamer) |

**Evidencia de la sesión:** captura de la reunión en Google Meet con los cuatro integrantes, mientras Diego comparte la página del [Sprint 2](Sprint-2) en la wiki (miércoles 4 de noviembre de 2026, 8:21 p. m.). La sesión quedó con transcripción y notas automáticas.

<img src="images/actas/semana-5-meet.png" width="800" alt="Captura de la reunión de la semana 5 en Google Meet con los cuatro integrantes y la página del Sprint 2 de la wiki compartida en pantalla">

## 2. Desarrollo de la reunión y participación

| Integrante | Aporte a la reunión |
| :--- | :--- |
| Diego Buitrago | Condujo la reunión con el resumen de productos de la iteración que preparó Hamer. Confirmó que las retrospectivas de Inception y del Sprint 1 quedaron cerradas el 31 de octubre, con el aporte de cada integrante y las decisiones para el siguiente sprint. Repasó las prioridades que salieron de esas retrospectivas y presentó la asignación de HU05 a HU08 según el orden del backlog. Leyó los requisitos de optimización y perfilamiento de las historias. Asumió la estrategia de pruebas del Sprint 2, la retroalimentación y la retrospectiva. |
| Hamer Patarroyo | Preparó y envió al grupo el resumen de los productos de la iteración que guió la reunión. Pidió revisar también la retrospectiva de Inception. Preguntó si solo estaban asignadas las primeras cuatro historias, y se confirmó que el backlog ya tiene asignadas todas. Recordó que el APK se entrega la semana siguiente. Desarrolla la HU07. |
| Guerel García | Explicó que una GitHub Action genera el APK al publicar un release y lo adjunta al release, sin compilar en una máquina local. Confirmó que no quedaron defectos abiertos del Sprint 1. Asumió la arquitectura, los diagramas y las decisiones del sprint, que actualizará al final con los modelos nuevos, y los artefactos de prueba. Desarrolla la HU05. |
| Juan Diego Bolaños | Confirmó que las tareas transversales TR-01 a TR-05 están cerradas en el tablero. Preguntó qué había quedado de estrategia de pruebas en la wiki y señaló que faltaba la del Sprint 2. Asumió completar el diseño de UI del Sprint 2 en la wiki, mantener la wiki al día y publicar esta acta. Desarrolla la HU06. |

## 3. Productos de la iteración

| Producto | Estado en la reunión |
| :--- | :--- |
| Retrospectiva de la iteración anterior | Cerrada el 31 de octubre: [Inception](Inception#-retrospectiva-de-inception) y [Sprint 1](Sprint-1#retrospectiva), con el aporte de cada integrante. |
| Reunión de la semana | Esta acta. |
| APK listo para instalar | Se entrega al cierre del Sprint 2. La Action del repositorio lo genera y lo adjunta al publicar el release. |
| Autoevaluación | Cada integrante completa cuatro evaluaciones en el curso: una de cada compañero y la propia. |
| Cinco historias implementadas | HU01 a HU04 están en el [release v1.0.0](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/releases/tag/v1.0.0). La HU05 completa la quinta historia del Sprint 2. |
| Microoptimizaciones y perfilamiento | Se aplican a todas las historias (ver la sección 5). |

El equipo repasó las prioridades que dejaron las retrospectivas:
- revisar la asignación de cada historia antes de empezar, para no repetir el cambio entre HU01 y HU02 del Sprint 1;
- revisar los entregables contra la rúbrica antes de cada corte;
- tener en `main` un release etiquetado con lo integrado antes del avance;
- abrir un PR por historia, aprobado por un compañero e integrado con *Squash and merge*;
- reportar los defectos como issues con label `bug`, algo que no se hizo en el Sprint 1;
- publicar el acta de cada semana.

## 4. Asignación de historias de usuario

Siguiendo el orden del backlog, cada integrante inicia una historia. La HU05 es la que falta para el Sprint 2, y HU06 a HU08 se adelantan del Sprint 3.

| ID | Historia | Puntos | Responsable | Milestone | Issues |
| :---: | :--- | :---: | :--- | :--- | :--- |
| HU05 | Consultar listado de coleccionistas | 3 | Guerel García | Sprint 2 | [#39 a #44](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=is%3Aissue+label%3AHU05) |
| HU06 | Consultar detalle de un coleccionista | 5 | Juan Diego Bolaños | Sprint 3 | [#49 a #54](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=is%3Aissue+label%3AHU06) |
| HU07 | Crear un álbum | 8 | Hamer Patarroyo | Sprint 3 | [#55 a #60](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=is%3Aissue+label%3AHU07) |
| HU08 | Asociar tracks a un álbum | 5 | Diego Buitrago | Sprint 3 | [#61 a #66](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=is%3Aissue+label%3AHU08) |
| | **Total** | **21** | | | |

La asignación coincide con la del [backlog del equipo en GitHub](https://github.com/users/willihamer/projects/5).

## 5. Requisitos técnicos de las historias

Para las historias del sprint, el equipo debe:
- aplicar microoptimizaciones con Android Lint, SonarQube u otras herramientas conocidas;
- usar hilos o corrutinas para evitar errores de tipo *Application Not Responding* (ANR);
- reducir el consumo de memoria de la aplicación;
- perfilar cada historia en al menos tres dispositivos móviles físicos diferentes para conocer su consumo.

## 6. Decisiones y acuerdos

1. **Una historia por integrante.** Cada integrante inicia su historia: HU05 Guerel, HU06 Juan Diego, HU07 Hamer y HU08 Diego.
2. **Optimización y perfilamiento obligatorios.** Todas las historias cumplen los requisitos de la sección 5.
3. **APK desde el release.** El APK del sprint se toma del release que genera la Action y se enlaza en la wiki.
4. **Documentación del Sprint 2 en la wiki.**
   - Diego: estrategia de pruebas, retroalimentación y retrospectiva.
   - Juan Diego: diseño de UI y actualización general de la wiki.
   - Guerel: arquitectura, diagramas, decisiones y artefactos de prueba. La arquitectura se actualiza al final del sprint, cuando se conozcan los modelos nuevos.
5. **Enlaces en Coursera.** El acta y los enlaces de entrega se publican en Coursera en cuanto estén listos, y cada integrante revisa que estén completos. En el Sprint 1 se subieron tarde.
6. **Retroalimentación del Sprint 1.** Cuando el curso publique la nota, el equipo revisa qué faltó y lo tiene en cuenta en los desarrollos y las entregas de este sprint.

## 7. Seguimiento y tareas asignadas

| Responsable | Compromiso | Estado al 8 de noviembre |
| :--- | :--- | :--- |
| Guerel García | Desarrollar la HU05 | Integrada en `develop` con el [PR #88](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/88). Pruebas en [Pruebas de HU05](Pruebas-HU05). |
| Juan Diego Bolaños | Desarrollar la HU06 | Issues #49 a #54 en *To-Do*. |
| Hamer Patarroyo | Desarrollar la HU07 | Issues #55 a #60 en *To-Do*. |
| Diego Buitrago | Desarrollar la HU08 | Issues #61 a #66 en *To-Do*. |
| Diego Buitrago | Estrategia de pruebas del Sprint 2 | Pendiente. |
| Juan Diego Bolaños | Diseño de UI del Sprint 2 en la wiki | [Sprint 2 § Diseño de UI](Sprint-2#diseno-de-ui) enlaza las pantallas de HU03 a HU05. Falta completar las del sprint. |
| Guerel García | Arquitectura, diagramas y decisiones | HU05 documentada en [Diseño de arquitectura](Dise%C3%B1o-de-Arquitectura). El resto, al cierre del sprint. |
| Guerel García | Artefactos de prueba | [Resultados de pruebas del 8 de noviembre](Resultados-de-Pruebas-2026-11-08), de la HU05. |
| Diego Buitrago | Retroalimentación y retrospectiva del Sprint 2 | Al cierre del sprint ([TR-20](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/68)). |
| Juan Diego Bolaños | Actualizar la wiki y publicar el acta | Esta acta. |
| Todos | Autoevaluación: cuatro evaluaciones por integrante | Individual, en el curso. |
| Todos | Revisar el backlog y publicar el acta y los enlaces en Coursera | Por hacer. |

## 8. Documentos relacionados

- [Sprint 2](Sprint-2)
- [Acta de semana 4](Acta-Semana-4)
- [Backlog de producto](Backlog-de-Producto)
- [Equipo y acuerdos](Equipo-y-Acuerdos)
