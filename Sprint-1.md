# 🚀 Sprint 1 (semanas 3-4)

**Objetivo:** HU01 y HU02, más la arquitectura base (red, repositorio, ViewModel, caché).

**Peso en la nota:** 10 % · **Milestone:** Sprint 1 · **Detalle de tareas:** [Backlog de producto](Backlog-de-Producto)

**Backlog del equipo en GitHub:** [Tablero del proyecto](https://github.com/users/willihamer/projects/5) · [Milestone Sprint 1 (issues del sprint)](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/milestone/2)

## Historias de usuario

| ID | Historia | Puntos | Estado |
| :---: | :--- | :---: | :---: |
| HU01 | Consultar catálogo de álbumes | 5 | ✅ |
| HU02 | Consultar detalle de un álbum | 5 | ✅ |

<a id="diseno-de-ui"></a>

## Diseño de UI

Pantallas y recorridos de las historias del sprint: [HU01](Diseno-por-Historia#hu01) · [HU02](Diseno-por-Historia#hu02). El [prototipo general](Prototipo-UX-UI) reúne los componentes y las transiciones.

<a id="arquitectura"></a>

## Arquitectura

El [diseño de arquitectura](Dise%C3%B1o-de-Arquitectura) documenta MVVM, Repository y Service Adapter con diagramas de clases, paquetes, componentes y secuencia. Incluye la base de HU01 y HU02 y su integración con HU03 y HU04. Corresponde a la versión publicada en el [release v1.0.0](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/releases/tag/v1.0.0).

<a id="estrategia-de-pruebas"></a>

## Estrategia de pruebas

La estrategia del sprint se enfoca en **pruebas E2E manuales y pruebas E2E automatizadas con Espresso** para HU01 y HU02. Está documentada en **[Estrategia de pruebas del Sprint 1](Estrategia-de-Pruebas-Sprint-1)**:

| Componente | Dónde verlo |
| :--- | :--- |
| Aplicación bajo pruebas, funcionalidades core, diagramas y modelos | [1. Aplicación bajo pruebas](Estrategia-de-Pruebas-Sprint-1#1-aplicación-bajo-pruebas) |
| Objetivos SMART, duración, jornada, recursos y presupuesto | [2. Contexto](Estrategia-de-Pruebas-Sprint-1#2-contexto-de-la-estrategia-de-pruebas) |
| Técnicas, niveles y tipos de prueba | [3. TNT](Estrategia-de-Pruebas-Sprint-1#3-tnt-técnicas-niveles-y-tipos-de-pruebas) |
| Distribución de esfuerzo y cronograma | [4. Distribución de esfuerzo](Estrategia-de-Pruebas-Sprint-1#4-distribución-de-esfuerzo) |
| Entorno, datos, matriz de dispositivos, elementos de interacción, 15 escenarios automatizados, 6 casos manuales y trazabilidad | [5. Diseño de las pruebas](Estrategia-de-Pruebas-Sprint-1#5-diseño-de-las-pruebas) |
| Convenciones, ejemplo y ejecución con Espresso | [6. Implementación con Espresso](Estrategia-de-Pruebas-Sprint-1#6-implementación-con-espresso) |
| Reporte de defectos como issues y reporte de resultados | [7. Defectos y resultados](Estrategia-de-Pruebas-Sprint-1#7-gestión-de-defectos-y-reporte-de-resultados) |
| Riesgos y supuestos | [8. Riesgos](Estrategia-de-Pruebas-Sprint-1#8-riesgos-y-supuestos) |

<a id="artefactos-de-prueba"></a>

## Artefactos de prueba

El [informe de resultados del 31 de octubre de 2026](Resultados-de-Pruebas-2026-10-31) reúne el inventario automatizado, la trazabilidad con la estrategia, los resultados por API y las evidencias de ejecución. Cubre HU01 y HU02 y los recorridos integrados con HU03 y HU04. Los casos manuales pendientes se distinguen de las pruebas automatizadas ejecutadas.

## Entregables

| Entregable | Enlace |
| :--- | :--- |
| APK listo para instalar | [Release v1.0.0](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/releases/tag/v1.0.0) |
| README con setup y dependencias | [README](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12#readme) |
| Documentos de diseño y arquitectura | [Diseño de arquitectura](Dise%C3%B1o-de-Arquitectura) |
| Estrategia de pruebas | [Estrategia de pruebas del Sprint 1](Estrategia-de-Pruebas-Sprint-1) |
| Inventario de pruebas | [Inventario automatizado](Resultados-de-Pruebas-2026-10-31#inventario-automatizado) |
| Scripts de prueba | [Pruebas Espresso](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/tree/main/app/src/androidTest/java/co/edu/uniandes/vinilos) |
| Reportes de defectos | [Defectos del informe](Resultados-de-Pruebas-2026-10-31#defectos-corregidos-durante-la-integración) · [issues con label `bug`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=label%3Abug) |
| Diseño arquitectónico (MVVM, Repository, Service Adapter) | [Diagramas y decisiones](Dise%C3%B1o-de-Arquitectura) |
| Pruebas E2E en Espresso | [Resultados y evidencias](Resultados-de-Pruebas-2026-10-31#resultados) |

## Reuniones

| Semana | Evidencia (acta o video) |
| :---: | :--- |
| 3 | [Acta semana 3](Acta-Semana-3) · [Planeación del sprint](Acta-Semana-3#planeacion-sprint-1) |
| 4 | [Acta semana 4](Acta-Semana-4) · [Revisión de la retroalimentación](Acta-Semana-4#4-revisión-de-la-retroalimentación-del-avance) |

<a id="retroalimentacion"></a>

## 💬 Retroalimentación de Uniandes

Retroalimentación del avance de la primera semana del sprint (revisión del corte del 25 de octubre de 2026). **Resultado del avance: 25,5 / 100.**

| Dimensión | Puntos | Comentario del tutor |
| :--- | :---: | :--- |
| Prácticas ágiles | 5,5 / 15 | Faltaba evidencia del aporte de cada integrante en la retrospectiva de Inception. |
| Documentación | 3 / 5 | Estrategia de pruebas completa; faltaba el diseño arquitectónico. |
| Diseño y construcción | 0 / 40 | *No dejen todo para lo último.* |
| Calidad | 17 / 40 | Bien por empezar con la estrategia y los diagramas; faltaba implementar las pruebas y completar los diagramas de arquitectura. |

**Causa principal:** en la fecha de revisión `main` solo tenía el commit inicial. El código estaba en `develop` y aún no había release, así que los criterios de construcción y calidad no se pudieron evaluar.

### Acciones frente a las observaciones

| Criterio | Puntos | Acción y evidencia | Responsable |
| :--- | :---: | :--- | :--- |
| El APK está en el repositorio | 0 / 2 | [APK en el release v1.0.0](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/releases/tag/v1.0.0), generado automáticamente. | Guerel |
| La versión aparece etiquetada como release | 0 / 2 | [Etiqueta `v1.0.0`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/releases/tag/v1.0.0) sobre `main`. | Guerel |
| El código está en la rama principal | 0 / 2 | HU01 a HU04 integradas de `develop` a `release` y a [`main`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/tree/main). | Guerel |
| Evidencia de las reuniones de las semanas 3 y 4 | 2 / 4 | Actas de las reuniones en la wiki, enlazadas en la [bitácora](Home#-bitácora-semanal): [semana 3](Acta-Semana-3) y [semana 4](Acta-Semana-4). | Juan Diego y Hamer |
| Retrospectiva de Inception | 1,5 / 3 | [Rehecha](Inception#-retrospectiva-de-inception) con estrella del equipo, aporte por integrante y decisiones. | Diego |
| Diseño arquitectónico en la wiki y sus diagramas | 0 / 7 | [Diseño de arquitectura](Dise%C3%B1o-de-Arquitectura) con diagramas de componentes, paquetes, clases y secuencia. | Guerel |
| El diseño refleja la implementación y el código es coherente | 0 / 10 | Diseño actualizado con la implementación de HU01 a HU04. | Guerel |
| La app implementa MVVM, Repository y Service Adapter | 0 / 10 | Código en `main`, descrito en el [diseño de arquitectura](Dise%C3%B1o-de-Arquitectura). | Todos |
| La app consume la API REST | 0 / 10 | Consumo de BackVynils desplegado en la nube por HTTPS, explicado en el README. | Guerel |
| El README permite construir la app | 0 / 5 | [README](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12#readme) actualizado con requisitos, ejecución y APK. | Guerel |
| La app implementa las HU de la iteración | 0 / 5 | HU01 y HU02 en `main`, además de HU03 y HU04. | Juan Diego, Guerel, Hamer y Diego |
| La app no genera errores desde Android L | 0 / 5 | Ejecutar las pruebas en varias versiones de Android desde el `minSdk` del proyecto, API 24 por [decisión del equipo](Acta-Semana-3#4-decisiones-y-acuerdos), y consultar con el equipo docente el soporte desde Android L. | Hamer |
| Cada HU tiene casos automatizados | 2 / 5 | [29 pruebas Espresso](Resultados-de-Pruebas-2026-10-31#inventario-automatizado) en [el repositorio](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/tree/main/app/src/androidTest/java/co/edu/uniandes/vinilos). | Todos |
| Las pruebas E2E se ejecutan con éxito | 0 / 5 | [Resultados](Resultados-de-Pruebas-2026-10-31#resultados): 87 ejecuciones satisfactorias en tres niveles de API. | Guerel |
| Se reportan los resultados; los errores como issues | 0 / 5 | Publicar el [informe de resultados](Resultados-de-Pruebas-2026-10-31) y registrar los defectos como [issues con label `bug`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=label%3Abug). | Guerel y Juan Diego |

<a id="velocidad"></a>

## 📈 Velocidad del equipo

Las gráficas salen de los *insights* del [tablero del proyecto](https://github.com/users/willihamer/projects/5) y cuentan tareas (issues). En la gráfica por tiempo, la línea morada es el trabajo **completado** y la verde el total de tareas, con las **abiertas** en su etiqueta; la distancia entre las dos es el trabajo pendiente, que es lo que muestra un *burndown*. La gráfica por sprint acumula las tareas completadas al cierre de cada milestone.

**Por tiempo** (12 al 31 de octubre de 2026):

<img src="images/velocidad/sprint-1-por-tiempo.png" width="640" alt="Gráfica de avance del tablero del 12 al 31 de octubre: 65 tareas en total; 5 completadas el 18 de octubre, 10 el 30 y 23 el 31">

**Por sprint** (tareas completadas acumuladas):

<img src="images/velocidad/sprint-1-por-sprint.png" width="420" alt="Tareas completadas acumuladas: 5 en Inception y 20 en el Sprint 1">

### Lectura de las gráficas

- El tablero arrancó con **65 tareas**: las de Inception y las de las 8 historias del MVP, repartidas en tres sprints.
- Las 5 tareas de Inception se cerraron el 18 de octubre. Las del Sprint 1 se cerraron casi todas el **30 y el 31 de octubre**, al final del sprint: la línea morada sube en escalón y no de forma gradual.
- El Sprint 1 cerró sus **20 tareas**.

### Reflexión de la estimación

| | Planeado | Real |
| :--- | :--- | :--- |
| Historias | HU01 y HU02 ([planeación](Acta-Semana-3#planeacion-sprint-1)) | HU01, HU02, HU03 y HU04 en el [release v1.0.0](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/releases/tag/v1.0.0) |
| Puntos de historia | 10 | 18 |

- **La estimación fue conservadora.** Con una sola historia por integrante, el equipo entregó casi el doble de puntos de los planeados: HU03 y HU04, previstas para el Sprint 2, se adelantaron y salieron en el mismo release.
- **El ritmo no fue parejo.** El trabajo se concentró en los últimos dos días, y en el avance el código todavía no estaba en `main`. Por eso la nota del avance fue baja aunque al final se entregó más de lo planeado, y de ahí la lección de la [retrospectiva](#retrospectiva): no dejar todo para lo último.
- **Consecuencia para la planeación:** la velocidad real del equipo era mayor a la estimada. Esto llevó a ampliar el alcance en el [Sprint 2](Sprint-2#velocidad).

<a id="retrospectiva"></a>

## 🔁 Retrospectiva

**Método:** estrella de mar (*starfish*), el mismo de [Inception](Inception#-retrospectiva-de-inception).

**Participantes:** Diego Buitrago · Guerel García · Hamer Patarroyo · Juan Diego Bolaños.

**Fecha:** 31 de octubre de 2026, 2:00 p. m. (GMT-5).

**Fuentes:** [acta de la semana 4](Acta-Semana-4) (30 de octubre de 2026), retroalimentación del avance, Pull Requests y release v1.0.0.

**Valoración del equipo:** el sprint terminó con lo planeado integrado y probado, pero el trabajo se concentró al final. En el avance el código no estaba en `main`, y eso explica la nota de 25,5. La lección del sprint es la que nos dejó el tutor: **no dejar todo para lo último.** La prioridad para el Sprint 2 es **estar más pendientes de la gestión y la asignación de tareas en el backlog.**

### ⭐ Estrella del equipo

| Eje | Qué concluimos | Lo planteó |
| :--- | :--- | :--- |
| 🟢 **Keep doing** | Escribir las pruebas Espresso junto con cada HU. | Juan Diego |
| 🟢 **Keep doing** | Mantener una arquitectura común: nadie tuvo que cambiarla al construir su HU. | Hamer y Diego |
| 🟢 **Keep doing** | Definir la estrategia de pruebas al inicio del sprint: fue lo mejor evaluado del avance. | Diego |
| 🔵 **Start** | Llevar a `main` con etiqueta lo integrado antes de cada corte, no solo al final. | Diego |
| 🔵 **Start** | Reportar cada defecto como issue en cuanto aparece. | Juan Diego |
| 🔵 **Start** | Aprobar cada Pull Request por un compañero antes de integrarlo. | Equipo |
| 🔴 **Stop** | Dejar la integración, el APK y la documentación para el último día. | Tutor y equipo |
| 🔴 **Stop** | Empezar una tarea sin confirmar antes a quién le corresponde. | Juan Diego |
| 🟣 **More of** | **Prioridad:** estar más pendientes de la gestión y la asignación de tareas en el backlog. | Diego |
| 🟣 **More of** | Documentar mientras se desarrolla: arquitectura y estrategia al ritmo del código. | Diego |
| 🟣 **More of** | Probar el flujo completo entre historias, no solo cada pantalla. | Guerel |
| 🟠 **Less of** | Concentrar el cierre en una sola persona. | Equipo |
| 🟠 **Less of** | Cambiar lo acordado sin actualizar el tablero ni la wiki. | Diego |

### 👥 Aporte de cada integrante

| Integrante | Qué aportó en el sprint | Qué funcionó | Qué mejoraría | Compromiso para el Sprint 2 |
| :--- | :--- | :--- | :--- | :--- |
| **Diego Buitrago** | Estrategia de pruebas, HU04 y revisión de la retroalimentación frente a la rúbrica. | La estrategia con escenarios y trazabilidad. | Mantenerla al día con el código: aún describe una interfaz distinta a la implementada. | Actualizar la estrategia con la implementación real y publicar la del Sprint 2. |
| **Guerel García** | HU02, QA final, arquitectura, resultados de pruebas, backend en la nube, APK y release v1.0.0. | Probar el flujo completo y conectar las historias entre sí. | El cierre se concentró en su último día de trabajo. | Repartir con el equipo las tareas de cierre. |
| **Hamer Patarroyo** | HU03 con sus pruebas y análisis del soporte de versiones de Android. | Construir sobre la arquitectura común sin cambiarla. | Dejar las reglas del repositorio y el soporte de versiones resueltos desde el inicio. | Configurar las reglas de ramas y sustentar el SDK mínimo. |
| **Juan Diego Bolaños** | Proyecto base, *design system*, HU01 con sus pruebas y acta de la semana 3. | Tener la base lista para que el equipo construyera encima. | Hubo una confusión de asignación: hizo HU01 y luego cambió con Guerel, que tomó HU02. | Confirmar la asignación antes de empezar y mantener el tablero al día. |

### ✅ Decisiones para el Sprint 2

| Decisión | Fecha | Cómo se verifica |
| :--- | :---: | :--- |
| **Prioridad:** revisar la asignación y el estado de las tareas del backlog en cada reunión de los lunes; ninguna tarea sin responsable real ni con el estado desactualizado. | Semanal | Tablero y backlog al día. |
| Revisar los entregables contra la rúbrica antes de cada corte. | 6 nov. | Lista revisada en la reunión previa al avance. |
| Tener en `main` un release etiquetado con lo integrado antes del avance. | 8 nov. | Etiqueta y APK en GitHub. |
| Abrir el PR de cada HU antes del fin de semana del cierre. | 12 nov. | Fecha del PR. |
| Aprobar cada PR por un compañero e integrarlo con *Squash and merge*. | 2 nov. | Reglas del repositorio y revisiones en cada PR. |
| Reportar los defectos como issues con label `bug`. | Continuo | Issues enlazados en el informe de resultados. |
| Publicar el acta de cada reunión en máximo 24 horas. | Semanal | Bitácora semanal. |
| Confirmar con el equipo docente el soporte desde Android L. | 2 nov. | Respuesta registrada en esta wiki. |

Estas decisiones se ratifican en la reunión del lunes 2 de noviembre de 2026.
