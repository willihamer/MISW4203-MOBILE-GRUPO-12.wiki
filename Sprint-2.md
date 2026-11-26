# 🚀 Sprint 2 (semanas 5-6)

**Objetivo:** HU05 a HU08 (8 HU acumuladas), más análisis de desempeño.

**Peso en la nota:** 20 % · **Milestone:** Sprint 2 · **Detalle de tareas:** [Backlog de producto](Backlog-de-Producto)

**Backlog del equipo en GitHub:** [Tablero del proyecto](https://github.com/users/willihamer/projects/5) · [Milestone Sprint 2 (issues del sprint)](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/milestone/3)

## Historias de usuario

**Alcance ampliado por la capacidad del equipo.** El plan original del Sprint 2 era HU03, HU04 y HU05. Como el equipo tenía capacidad, HU03 y HU04 se adelantaron y se entregaron en el Sprint 1, en el [release v1.0.0](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/releases/tag/v1.0.0). Así, el Sprint 2 pudo aumentar su alcance: además de la HU05, adelanta HU06 a HU08 del Sprint 3, con una historia por integrante. El reparto se acordó en el [acta de la semana 5](Acta-Semana-5#4-asignación-de-historias-de-usuario).

| ID | Historia | Puntos | Responsable | Estado |
| :---: | :--- | :---: | :--- | :---: |
| HU05 | Consultar listado de coleccionistas | 3 | Guerel García | ✅ |
| HU06 | Consultar detalle de un coleccionista | 5 | Juan Diego Bolaños | ⬜ |
| HU07 | Crear un álbum | 8 | Hamer Patarroyo | ⬜ |
| HU08 | Asociar tracks a un álbum | 5 | Diego Buitrago | ⬜ |
| | **Total** | **21** | | |

<a id="diseno-de-ui"></a>

## Diseño de UI

Pantallas y recorridos de las historias del sprint: [HU05](Diseno-por-Historia#hu05) · [HU06](Diseno-por-Historia#hu06) · [HU07](Diseno-por-Historia#hu07) · [HU08](Diseno-por-Historia#hu08). El [prototipo general](Prototipo-UX-UI) reúne los componentes y las transiciones.

<a id="arquitectura"></a>

## Arquitectura

El [diseño de arquitectura](Dise%C3%B1o-de-Arquitectura) incluye HU05: listado, búsqueda y selección de coleccionistas. HU06 a HU08 se documentan al cierre del sprint, con los modelos nuevos. HU03 y HU04 quedaron documentadas en el Sprint 1.

<a id="estrategia-de-pruebas"></a>

## Estrategia de pruebas

La estrategia del sprint mantiene la del [Sprint 1](Estrategia-de-Pruebas-Sprint-1): **pruebas E2E manuales y pruebas E2E automatizadas con Espresso**, ahora para HU01 a HU08. Suma la **regresión** de las historias anteriores y el **análisis de desempeño** en dispositivos físicos. Está documentada en **[Estrategia de pruebas del Sprint 2](Estrategia-de-Pruebas-Sprint-2)**:

| Componente | Dónde verlo |
| :--- | :--- |
| Aplicación bajo pruebas, funcionalidades core, diagramas y modelos | [1. Aplicación bajo pruebas](Estrategia-de-Pruebas-Sprint-2#1-aplicación-bajo-pruebas) |
| Objetivos SMART, duración, jornada, recursos y presupuesto | [2. Contexto](Estrategia-de-Pruebas-Sprint-2#2-contexto-de-la-estrategia-de-pruebas) |
| Técnicas, niveles y tipos de prueba | [3. TNT](Estrategia-de-Pruebas-Sprint-2#3-tnt-técnicas-niveles-y-tipos-de-pruebas) |
| Distribución de esfuerzo y cronograma | [4. Distribución de esfuerzo](Estrategia-de-Pruebas-Sprint-2#4-distribución-de-esfuerzo) |
| Entorno, datos, matriz de dispositivos, elementos de interacción, 60 escenarios automatizados, 11 casos manuales y trazabilidad | [5. Diseño de las pruebas](Estrategia-de-Pruebas-Sprint-2#5-diseño-de-las-pruebas) |
| Convenciones, ejemplo y ejecución con Espresso | [6. Implementación con Espresso](Estrategia-de-Pruebas-Sprint-2#6-implementación-con-espresso) |
| Dispositivos, escenarios, métricas, procedimiento y criterios del perfilamiento | [7. Análisis de desempeño](Estrategia-de-Pruebas-Sprint-2#7-análisis-de-desempeño) |
| Reporte de defectos como issues y reporte de resultados | [8. Defectos y resultados](Estrategia-de-Pruebas-Sprint-2#8-gestión-de-defectos-y-reporte-de-resultados) |
| Riesgos y supuestos | [9. Riesgos](Estrategia-de-Pruebas-Sprint-2#9-riesgos-y-supuestos) |

<a id="artefactos-de-prueba"></a>

## Artefactos de prueba

Para HU05, consultar los [resultados del 8 de noviembre de 2026](Resultados-de-Pruebas-2026-11-08). La suite completa de HU01 a HU08 (57 pruebas E2E con Espresso y 108 unitarias, 0 fallos) se ejecutó para el [release v2.0.0](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/releases/tag/v2.0.0), y el análisis de desempeño está en [Perfilamiento del Sprint 2](Perfilamiento-Sprint-2). Las pruebas de HU03 y HU04, entregadas en el Sprint 1, están en el [informe de integración del 31 de octubre de 2026](Resultados-de-Pruebas-2026-10-31).

<a id="desempeno"></a>

## Desempeño

La iteración pide, para las historias de las iteraciones 1 y 2, evitar los errores *Application Not Responding* (ANR) con hilos o corrutinas, aplicar microoptimizaciones, reducir el consumo de memoria y perfilar la app en al menos tres dispositivos.

| Criterio de evaluación | Puntos | Dónde verlo |
| :--- | :---: | :--- |
| La aplicación evidencia el uso de buenas prácticas para evitar ANRs | 10 | [Concurrencia para evitar ANR](Concurrencia-y-Microoptimizaciones#1-concurrencia-para-evitar-anr): flujo de una consulta, prácticas aplicadas con su ubicación en el código y cómo se verifican |
| La aplicación evidencia el uso de micro-optimizaciones | 5 | [Microoptimizaciones](Concurrencia-y-Microoptimizaciones#2-microoptimizaciones): las del diseño de la app, las corregidas con Lint y las de la revisión contra el capítulo 12 |
| La aplicación evidencia el uso de buenas prácticas para el consumo de memoria | 10 | [Buenas prácticas de memoria](Buenas-Practicas-de-Memoria): `LruCache` en los repositorios, Glide con caché y tamaño de la vista, y liberación de vistas en `onDestroyView` |
| La wiki incluye un detalle de las micro-optimizaciones realizadas | 3 | [Microoptimizaciones](Concurrencia-y-Microoptimizaciones#2-microoptimizaciones) y [Análisis con Android Lint](Concurrencia-y-Microoptimizaciones#3-análisis-con-android-lint), con los avisos antes y después |
| La wiki incluye un reporte del perfilamiento | 3 | [Perfilamiento del Sprint 2](Perfilamiento-Sprint-2): CPU, memoria, fluidez, arranque y red por historia, con gráficas y videos |
| La estrategia de pruebas incluye la descripción del análisis de desempeño | 3 | [Estrategia de pruebas, sección 7](Estrategia-de-Pruebas-Sprint-2#7-análisis-de-desempeño) |

## Entregables

| Entregable | Enlace |
| :--- | :--- |
| APK listo para instalar | [Release v2.0.0](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/releases/tag/v2.0.0) con `vinilos-debug.apk` |
| README con setup y dependencias | [README](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12#readme) |
| Documentos de diseño y arquitectura | [Diseño de arquitectura](Dise%C3%B1o-de-Arquitectura) · [Trazabilidad de arquitectura](Trazabilidad-de-Arquitectura) · [Diseño por historia](Diseno-por-Historia) |
| Estrategia de pruebas | [Estrategia de pruebas del Sprint 2](Estrategia-de-Pruebas-Sprint-2) |
| Inventario de pruebas | [Escenarios E2E de HU01 a HU08](Estrategia-de-Pruebas-Sprint-2#54-escenarios-e2e-automatizados) · [Pruebas de HU05](Pruebas-HU05) |
| Scripts de prueba | [Pruebas Espresso](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/tree/v2.0.0/app/src/androidTest/java/co/edu/uniandes/vinilos) y [pruebas unitarias](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/tree/v2.0.0/app/src/test/java/co/edu/uniandes/vinilos) del release v2.0.0 |
| Reportes de defectos | [Issues con label `bug`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=label%3Abug) · [Defectos del perfilamiento](Perfilamiento-Sprint-2#6-defectos-encontrados) |
| Análisis de desempeño: CPU y memoria | [Perfilamiento del Sprint 2](Perfilamiento-Sprint-2) |
| Análisis estático y dinámico | Análisis estático: [Análisis con Android Lint](Concurrencia-y-Microoptimizaciones#3-análisis-con-android-lint) |

## Reuniones

| Semana | Evidencia (acta o video) |
| :---: | :--- |
| 5 | [Acta semana 5](Acta-Semana-5) |
| 6 | [Acta semana 6](Acta-Semana-6) |

<a id="retroalimentacion"></a>

## 💬 Retroalimentación de Uniandes

Retroalimentación del avance del Sprint 2. **Resultado del avance: 66 / 100.**

| Dimensión | Puntos | Comentario del tutor |
| :--- | :---: | :--- |
| Prácticas ágiles | 5 / 12 | *Bien!* La retrospectiva cumple los criterios. Faltaban el APK, el release y el código en `main`, y había evidencia de la reunión de una sola semana. |
| Documentación | 3 / 12 | *No dejen todo para lo último.* Faltaban la gráfica de velocidad, el detalle de las microoptimizaciones y el reporte del perfilamiento: "No vi las gráficas del profiler y el análisis". |
| Diseño y construcción | 30 / 48 | *Van por buen camino.* ANR, consumo de la API y README con la nota completa. Observaciones sobre UML, interfaces de repositorio, microoptimizaciones y memoria. |
| Calidad | 28 / 28 | *Van bien!* Estrategia de pruebas, cinco historias, ejecución desde Android L, Espresso y resultados con la nota completa. |

**Causa principal:** en la fecha de revisión, `main` no tenía lo del Sprint 2 ni un release nuevo con su APK, y la wiki aún no documentaba el desempeño (velocidad, microoptimizaciones y perfilamiento). Las observaciones del Sprint 1 sobre Android L, las pruebas E2E y los resultados sí quedaron resueltas: Calidad obtuvo la nota completa.

### Acciones frente a las observaciones

| Criterio | Puntos | Acción y evidencia | Responsable |
| :--- | :---: | :--- | :--- |
| El APK está en el repositorio | 0 / 2 | Release del Sprint 2 con el APK que genera la Action del repositorio, en [Releases](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/releases). | Juan Diego |
| La versión aparece etiquetada como release | 0 / 2 | Etiqueta del release del Sprint 2 sobre `main` ([TR-14](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/26)). | Juan Diego |
| El código está en la rama principal | 0 / 2 | Integrar `develop` en `release` y en [`main`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/tree/main) con HU05 a HU08 y las mejoras de desempeño. | Juan Diego |
| Evidencia de las reuniones de las semanas 5 y 6 | 1 / 2 | Actas de las [semana 5](Acta-Semana-5) y [semana 6](Acta-Semana-6), enlazadas en la [bitácora](Home#-bitácora-semanal). | Juan Diego |
| La wiki incluye la gráfica de velocidad | 0 / 3 | Gráficas de avance del [tablero](https://github.com/users/willihamer/projects/5) por tiempo y por sprint, con su lectura y la reflexión de la estimación: [Sprint 1](Sprint-1#velocidad) y [Sprint 2](Sprint-2#velocidad). | Diego |
| La wiki incluye un detalle de las microoptimizaciones | 0 / 3 | [Microoptimizaciones](Concurrencia-y-Microoptimizaciones#2-microoptimizaciones) y [análisis con Android Lint](Concurrencia-y-Microoptimizaciones#3-análisis-con-android-lint), con los avisos antes y después. | Diego |
| La wiki incluye un reporte del perfilamiento | 0 / 3 | Gráficas del Android Studio Profiler y su análisis por historia en al menos tres dispositivos, según la [sección 7 de la estrategia de pruebas](Estrategia-de-Pruebas-Sprint-2#7-análisis-de-desempeño). Publicado en [Perfilamiento del Sprint 2](Perfilamiento-Sprint-2). | Juan Diego |
| Diagramas de clases, paquetes y componentes para 5 HU | 2 / 3 | Diagrama de paquetes en notación UML en el [diseño de arquitectura](Dise%C3%B1o-de-Arquitectura). | Guerel |
| El código es coherente con el diseño arquitectónico | 4 / 5 | Diagrama de componentes en UML, específico para la app y redactado solo en español. | Guerel |
| La app implementa MVVM, Repository y Service Adapter | 4 / 5 | Repositorios como interfaz con su implementación, y ViewModels que dependen de la interfaz ([PR #93](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/93)). | Hamer |
| La app evidencia el uso de microoptimizaciones | 0 / 5 | Correcciones de Lint ([PR #92](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/92)) y microoptimizaciones del capítulo 12 ([PR #94](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/94)), detalladas en [Concurrencia y microoptimizaciones](Concurrencia-y-Microoptimizaciones). | Hamer y Diego |
| La app evidencia buenas prácticas para el consumo de memoria | 0 / 10 | "Revisen los recursos de caching dados en el curso": aplicar las técnicas de los codelabs de caché, como `LruCache` en los repositorios y `DiskCacheStrategy` en Glide, y documentarlas en la wiki. Hecho en el [PR #120](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/120) y documentado en [Buenas prácticas de memoria](Buenas-Practicas-de-Memoria). | Juan Diego |

<a id="velocidad"></a>

## 📈 Velocidad del equipo

Las gráficas salen de los *insights* del [tablero del proyecto](https://github.com/users/willihamer/projects/5) y cuentan tareas (issues). En la gráfica por tiempo, la línea morada es el trabajo **completado** y la verde el total de tareas, con las **abiertas** en su etiqueta; la distancia entre las dos es el trabajo pendiente, que es lo que muestra un *burndown*. La gráfica por sprint acumula las tareas completadas al cierre de cada milestone.

**Por tiempo** (12 de octubre al 16 de noviembre de 2026):

<img src="images/velocidad/sprint-2-por-tiempo.png" width="760" alt="Gráfica de avance del tablero del 12 de octubre al 16 de noviembre: completadas 29 el 3 de noviembre, 35 el 11, 36 el 14 y 63 el 16; las tareas abiertas suben de 30 a 54 el 14 de noviembre">

**Por sprint** (tareas completadas acumuladas):

<img src="images/velocidad/sprint-2-por-sprint.png" width="560" alt="Tareas completadas acumuladas: 5 en Inception, 20 en el Sprint 1 y 38 en el Sprint 2">

### Lectura de las gráficas

- El Sprint 2 cerró sus **38 tareas**: las de HU03 a HU08 y las transversales del sprint. HU03 y HU04 están en este milestone aunque se entregaron en el release del Sprint 1.
- Del 3 al 14 de noviembre la línea morada casi no sube, aunque en ese tiempo se integraron HU05 a HU08 en `develop`. Las tarjetas se movieron a *Done* el 16 de noviembre, al cerrar el sprint. **El tablero no reflejó el avance real día a día**, y por eso la [retrospectiva](#retrospectiva) pone como prioridad estar más pendientes del tablero.
- El 14 de noviembre las tareas abiertas suben de 30 a 54: son las **24 tareas nuevas de HU09 a HU12** para el Sprint 3.

### Reflexión de la estimación

| | Plan de Inception | Plan ajustado en la [semana 5](Acta-Semana-5#4-asignación-de-historias-de-usuario) | Real |
| :--- | :--- | :--- | :--- |
| Historias | HU03, HU04 y HU05 | HU05, HU06, HU07 y HU08, una por integrante | HU05 a HU08 integradas y entregadas en el release del Sprint 2 |
| Puntos de historia | 11 | 21 | 21 |

- **La estimación ajustada se cumplió.** Con la velocidad que mostró el Sprint 1, el equipo planeó una historia por integrante y entregó las cuatro, además del trabajo de desempeño: Lint, interfaces de repositorio, microoptimizaciones y migración a Android 5.
- **El MVP se completó un sprint antes.** El MVP planeado en Inception era de 8 historias (HU01 a HU08, 39 puntos), y al cierre del Sprint 2 quedaron las 8 entregadas.

### Decisión: ampliar el alcance a 12 historias

Al ver que la velocidad del equipo era mayor a la necesaria para desarrollar las 8 historias del MVP, **el equipo decidió en conjunto desarrollar 4 historias más** en el Sprint 3, para un alcance final de **12 historias (55 puntos)**:

| ID | Historia | Puntos | Responsable |
| :---: | :--- | :---: | :--- |
| HU09 | Comentar un álbum | 5 | Guerel García |
| HU10 | Agregar artistas favoritos | 3 | Juan Diego Bolaños |
| HU11 | Agregar álbum a coleccionista | 5 | Hamer Patarroyo |
| HU12 | Agregar músicos a una banda | 3 | Diego Buitrago |

Por esta decisión:
- las tareas de HU06 a HU08 se movieron del milestone Sprint 3 al Sprint 2;
- se crearon las 24 tareas de HU09 a HU12 en el milestone Sprint 3, con sus criterios de aceptación en el [backlog de producto](Backlog-de-Producto#hu09---comentar-un-álbum).

<a id="retrospectiva"></a>

## 🔁 Retrospectiva

**Método:** estrella de mar (*starfish*), el mismo de [Inception](Inception#-retrospectiva-de-inception) y del [Sprint 1](Sprint-1#retrospectiva).

**Participantes:** Diego Buitrago · Guerel García · Hamer Patarroyo · Juan Diego Bolaños.

**Fecha:** domingo 15 de noviembre de 2026.

**Fuentes:** actas de las [semana 5](Acta-Semana-5) y [semana 6](Acta-Semana-6), [retroalimentación del avance](#retroalimentacion), Pull Requests #88 a #94 y el [tablero del proyecto](https://github.com/users/willihamer/projects/5).

**Valoración del equipo:** mejoramos. El avance pasó de 25,5 a **66 / 100**. Calidad obtuvo la nota completa (28 / 28), las buenas prácticas para evitar ANR 10 / 10, y la app ya funciona desde Android 5 con todas sus pruebas E2E. Las cinco historias exigidas quedaron integradas, y además HU06 a HU08. Lo que nos sigue costando es lo que no es código: el tablero no reflejaba el avance real, el release no llegó a `main` antes del corte y el desempeño se documentó tarde. La prioridad para el Sprint 3 es **estar más pendientes del tablero del proyecto**.

### ⭐ Estrella del equipo

| Eje | Qué concluimos | Lo planteó |
| :--- | :--- | :--- |
| 🟢 **Keep doing** | Escribir las pruebas Espresso con cada HU y correr la suite completa antes de integrar. | Guerel |
| 🟢 **Keep doing** | Repartir el trabajo transversal por temas: Lint, interfaces de repositorio, microoptimizaciones y perfilamiento. | Hamer |
| 🔵 **Start** | Mover la tarjeta en el tablero el mismo día en que se avanza o se integra una tarea. | Diego |
| 🔵 **Start** | Probar cada historia en el emulador Nexus 5 con Android 5 antes de abrir su PR. | Juan Diego |
| 🔴 **Stop** | Dejar el release y la documentación del desempeño para después del corte. | Equipo |
| 🟣 **More of** | **Prioridad:** revisar el tablero en cada reunión; ninguna tarjeta terminada en TO-DO. | Diego |
| 🟣 **More of** | Pedir la aprobación de un compañero en cada PR. | Hamer |
| 🟠 **Less of** | Esperar a la retroalimentación para revisar la rúbrica. | Juan Diego |

### 👥 Aporte de cada integrante

| Integrante | Qué aportó en el sprint | Compromiso para el Sprint 3 |
| :--- | :--- | :--- |
| **Diego Buitrago** | HU08, estrategia de pruebas del Sprint 2, migración a Android 5, microoptimizaciones y su documentación, retroalimentación y planeación del Sprint 3. | HU12, gráfica de velocidad y retrospectiva del Sprint 3. |
| **Guerel García** | HU05 con sus pruebas y resultados, y arquitectura de HU05. | HU09 y diagramas de paquetes y componentes en UML. |
| **Hamer Patarroyo** | HU07, revisión con Lint e interfaces de repositorio. | HU11 y revisión de los PR del equipo. |
| **Juan Diego Bolaños** | Actas de las semanas 5 y 6, diseño de UI del sprint y HU06. | HU10, prácticas de memoria, perfilamiento y release del Sprint 2. |

### ✅ Decisiones para el Sprint 3

| Decisión | Fecha | Cómo se verifica |
| :--- | :---: | :--- |
| **Prioridad:** revisar el tablero en cada reunión y mover cada tarjeta el día en que cambia su estado. | Semanal | Tablero sin tarjetas terminadas en TO-DO. |
| Publicar el release del Sprint 2 en `main` con su APK antes de empezar las historias del Sprint 3. | 16 nov. | Etiqueta y APK en GitHub. |
| Tener en `main` un release con lo integrado antes del corte de la semana 7. | 22 nov. | Etiqueta y APK en GitHub. |
| Documentar el desempeño (memoria y perfilamiento) mientras se implementa, no al cierre. | 22 nov. | Páginas en la wiki antes del corte. |
| Revisar los entregables contra la rúbrica al inicio de cada semana. | Semanal | Lista revisada en la reunión. |

Estas decisiones se ratifican en la reunión de inicio del Sprint 3.
