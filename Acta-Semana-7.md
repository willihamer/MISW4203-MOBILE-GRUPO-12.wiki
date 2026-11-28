# Acta de reunión de la semana 7

| Campo | Detalle |
| :--- | :--- |
| Proyecto | Vinilos móvil - MISW4203 - Grupo 12 |
| Fecha | Miércoles 18 de noviembre de 2026, 8:00 p. m. (GMT-5) |
| Modalidad | Reunión virtual en Google Meet (sesión transcrita y con notas automáticas) |
| Etapa | Sprint 3, semana 7 - inicio del sprint final |
| Asistentes | Diego Alejandro Buitrago Quintero; Guerel García Quispe; Juan Diego Bolaños Peña; William Hamer Patarroyo |

**Objetivo:** cerrar lo pendiente del Sprint 2, confirmar el alcance final del proyecto, asignar HU09 a HU12 y repartir las pruebas, la accesibilidad y el desempeño de la entrega final.

**Resultado:** la retrospectiva del Sprint 2 está publicada, y HU01 a HU08 están entregadas en el [release v2.0.0](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/releases/tag/v2.0.0), a la espera de la retroalimentación. Con la velocidad que lleva, el equipo decidió completar las **12 historias de usuario** del backlog. Cada integrante desarrolla una historia del Sprint 3 en el orden ya sorteado: HU09 Guerel, HU10 Juan Diego, HU11 Hamer y HU12 Diego. También se repartieron las pruebas con Espresso, las pruebas de reconocimiento aleatorias (*monkey*), la revisión de accesibilidad y el desempeño. La entrega final queda lista, a más tardar, el sábado 28 de noviembre.

## 1. Integrantes del equipo

| # | Nombre completo | GitHub |
| :---: | :--- | :--- |
| 1 | Diego Alejandro Buitrago Quintero | [@diegobuit](https://github.com/diegobuit) |
| 2 | Guerel García Quispe | [@guerelgq](https://github.com/guerelgq) |
| 3 | Juan Diego Bolaños Peña | [@juandiego-uniandes](https://github.com/juandiego-uniandes) |
| 4 | William Hamer Patarroyo | [@willihamer](https://github.com/willihamer) |

**Evidencia de la sesión:** transcripción y notas automáticas de Google Meet, con los cuatro integrantes invitados.

## 2. Desarrollo de la reunión y participación

| Integrante | Aporte a la reunión |
| :--- | :--- |
| Diego Buitrago | Condujo la reunión. Confirmó que la retrospectiva del Sprint 2 está lista y que el equipo es el grupo 12 en la autoevaluación del curso. Explicó que la velocidad del equipo permitió entregar las 8 historias del MVP y propuso completar las 4 restantes. Asumió la estrategia de pruebas y los casos con Espresso de las 12 historias, la documentación del desempeño y la retroalimentación de la entrega anterior. Desarrolla la HU12. |
| Hamer Patarroyo | Preguntó si había que desarrollar más historias, lo que llevó a fijar el alcance en 12. Desarrolla la HU11. |
| Guerel García | Asumió la revisión de accesibilidad con Android Accessibility Scanner o de forma manual, y su documentación en la wiki. Desarrolla la HU09. |
| Juan Diego Bolaños | Preguntó cómo cerrar las tareas para que el burndown refleje el avance. Asumió las pruebas de reconocimiento aleatorias con *monkey* y el perfilamiento final, y su documentación en la wiki. También asumió el seguimiento de los defectos reportados, el release del Sprint 3 con el APK y esta acta. Desarrolla la HU10. |

## 3. Cierre del Sprint 2 y alcance del proyecto

| Tema | Estado en la reunión |
| :--- | :--- |
| Historias del MVP | HU01 a HU08 entregadas en el [release v2.0.0](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/releases/tag/v2.0.0), con su APK. El MVP planeado en Inception se completó un sprint antes. |
| Diseño y arquitectura | Diagramas de paquetes y componentes actualizados en UML en [Diseño de arquitectura](Dise%C3%B1o-de-Arquitectura). |
| Retrospectiva del Sprint 2 | Publicada en [Sprint 2 § Retrospectiva](Sprint-2#retrospectiva), con la prioridad de mantener el tablero al día. |
| Velocidad del equipo | Gráfica y reflexión de la estimación en [Sprint 2 § Velocidad](Sprint-2#velocidad). |
| Retroalimentación del Sprint 2 | Diego la comparte con el equipo cuando el curso la publique. Está en [Sprint 2 § Retroalimentación](Sprint-2#retroalimentacion). |
| Alcance final | Las 12 historias del [backlog](Backlog-de-Producto): HU01 a HU08 entregadas y HU09 a HU12 en este sprint. |

**Tablero y burndown.** Al terminar una tarea, el responsable cierra el issue como completado y mueve la tarjeta a *Done* en el [tablero](https://github.com/users/willihamer/projects/5). Así el burndown del Sprint 3 muestra el avance real, que fue la prioridad de la retrospectiva del Sprint 2.

## 4. Asignación de historias del Sprint 3

Se mantiene el orden sorteado en el backlog: una historia por integrante.

| ID | Historia | Puntos | Responsable | Issues | Estado al 22 de noviembre |
| :---: | :--- | :---: | :--- | :--- | :--- |
| HU09 | Comentar un álbum | 5 | Guerel García | [#95 a #100](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=is%3Aissue+label%3AHU09) | Integrada en `develop` con el [PR #127](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/127). Tareas cerradas. |
| HU10 | Agregar artistas favoritos | 3 | Juan Diego Bolaños | [#101 a #106](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=is%3Aissue+label%3AHU10) | En desarrollo. |
| HU11 | Agregar álbum a coleccionista | 5 | Hamer Patarroyo | [#107 a #112](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=is%3Aissue+label%3AHU11) | En desarrollo. |
| HU12 | Agregar músicos a una banda | 3 | Diego Buitrago | [#113 a #118](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=is%3Aissue+label%3AHU12) | En desarrollo. |
| | **Total** | **16** | | | |

## 5. Pruebas, accesibilidad y desempeño

| Frente | Qué se hace | Responsable |
| :--- | :--- | :--- |
| Estrategia de pruebas | Definir la estrategia del Sprint 3 para las 12 historias y documentar sus resultados. | Diego |
| Pruebas con Espresso | Casos y scripts E2E de las 12 historias. Cada integrante deja las pruebas de su historia en la tarea 06. | Diego y todos |
| Pruebas de reconocimiento aleatorias | Ejecutar *monkey* sobre la app, perfilar esas ejecuciones y documentar los resultados y las optimizaciones en la wiki. | Juan Diego |
| Accesibilidad | Revisión con Android Accessibility Scanner y TalkBack o de forma manual, con sus correcciones y evidencias en la wiki. | Guerel |
| Desempeño | Documentar en la wiki las microoptimizaciones y el análisis de desempeño de CPU y memoria del sprint. | Diego |
| Defectos | Todo defecto se reporta como issue con label `bug`. Se verifican y cierran los abiertos del Sprint 2 ([#119](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/119), [#123 a #126](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=is%3Aissue+label%3Abug)). | Juan Diego y todos |

Cada frente tiene su página en la wiki, enlazada desde [Sprint 3 § Artefactos de prueba](Sprint-3#artefactos-de-prueba).

## 6. Decisiones y acuerdos

1. **Doce historias de usuario.** El proyecto se entrega con HU01 a HU12.
2. **Una historia por integrante.** HU09 Guerel, HU10 Juan Diego, HU11 Hamer y HU12 Diego.
3. **Entrega final a más tardar el sábado 28 de noviembre.** Cada integrante organiza su tiempo para no dejar trabajo al último momento.
4. **Alcance de las pruebas aleatorias.** Si *monkey* no recorre todas las historias, se acepta el alcance que obtenga la exploración aleatoria. No se modifica el algoritmo para forzar la cobertura.
5. **Tablero al día.** Cada tarea terminada se cierra como issue y su tarjeta se mueve a *Done* el mismo día.
6. **Documentación en la wiki mientras se trabaja.** Cada frente de la sección 5 se documenta en su propia página, no al cierre.
7. **Release del Sprint 3.** Juan Diego publica el release en `main` con el APK cuando estén integradas las cuatro historias ([TR-18](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/48)).
8. **Acta y autoevaluación.** Juan Diego publica esta acta en la wiki y su enlace en Coursera. Cada integrante completa la autoevaluación y coevaluación como grupo 12.

## 7. Seguimiento y tareas asignadas

| Responsable | Compromiso | Estado al cierre del sprint (28 de noviembre) |
| :--- | :--- | :--- |
| Guerel García | Desarrollar la HU09 | Integrada con el [PR #127](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/127). |
| Guerel García | Revisión de accesibilidad y su documentación en la wiki | Hecho: HU01 a HU09 en el [PR #128](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/128) y HU10 a HU12 en el [PR #142](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/142), con las evidencias en [Accesibilidad del Sprint 3](Accesibilidad-Sprint-3). |
| Guerel García | Arquitectura y diagramas UML con los modelos de HU09 a HU12 | Hecho: [Diseño de arquitectura](Dise%C3%B1o-de-Arquitectura) con HU01 a HU12. |
| Juan Diego Bolaños | Desarrollar la HU10 | Integrada con el [PR #130](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/130). |
| Juan Diego Bolaños | Pruebas de reconocimiento aleatorias con *monkey* y perfilamiento | Hecho: [Monkey](Resultados-de-Pruebas-Sprint-3#monkey) y [Perfilamiento del Sprint 3](Perfilamiento-Sprint-3). |
| Juan Diego Bolaños | Documentar las pruebas aleatorias y las optimizaciones en la wiki | Hecho: [Resultados de pruebas del Sprint 3](Resultados-de-Pruebas-Sprint-3#monkey). |
| Juan Diego Bolaños | Verificar y cerrar los defectos reportados (#123 a #126) | Hecho: corregidos en el [PR #135](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/135) y verificados en [Reportes de defectos del Sprint 3](Reportes-de-Defectos-Sprint-3). |
| Juan Diego Bolaños | Release del Sprint 3 en `main` con el APK | Hecho: [release v3.0.0](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/releases/tag/v3.0.0) ([TR-18](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/48)). |
| Juan Diego Bolaños | Acta de la semana 7 en la wiki y su enlace en Coursera | Esta acta. |
| Hamer Patarroyo | Desarrollar la HU11 | Integrada con el [PR #129](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/129). |
| Hamer Patarroyo | Revisión con Lint y de los PR del equipo | Permanente. |
| Diego Buitrago | Desarrollar la HU12 | Integrada con el [PR #131](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/131). |
| Diego Buitrago | Estrategia de pruebas, casos y scripts con Espresso de las 12 historias | Hecho: [Estrategia de pruebas del Sprint 3](Estrategia-de-Pruebas-Sprint-3) y [scripts de Espresso](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/tree/main/app/src/androidTest/java/co/edu/uniandes/vinilos). |
| Diego Buitrago | Documentar las microoptimizaciones y el análisis de desempeño | Hecho: [Microoptimizaciones del Sprint 3](Microoptimizaciones-Sprint-3) y [Buenas prácticas del Sprint 3](Buenas-Practicas-Sprint-3). El análisis de CPU y memoria quedó en el [perfilamiento](Perfilamiento-Sprint-3). |
| Diego Buitrago | Compartir la retroalimentación del Sprint 2 | Hecho: [Sprint 2 § Retroalimentación](Sprint-2#retroalimentacion). |
| Diego Buitrago | Velocidad, burndown y retrospectiva del Sprint 3 ([TR-22](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/70)) | Hecho: [velocidad](Sprint-3#velocidad) y [retrospectiva](Sprint-3#retrospectiva). |
| Todos | Autoevaluación y coevaluación en Coursera como grupo 12 | Individual. |
| Todos | Mover las tarjetas del tablero y revisar los PR con *Squash and merge* | Permanente. |

## 8. Documentos relacionados

- [Sprint 3](Sprint-3)
- [Acta de semana 6](Acta-Semana-6)
- [Accesibilidad del Sprint 3](Accesibilidad-Sprint-3)
- [Sprint 2 § Retrospectiva](Sprint-2#retrospectiva)
- [Backlog de producto](Backlog-de-Producto)
- [Equipo y acuerdos](Equipo-y-Acuerdos)
