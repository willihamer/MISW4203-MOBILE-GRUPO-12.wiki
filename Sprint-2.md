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

Para HU05, consultar los [resultados del 8 de noviembre de 2026](Resultados-de-Pruebas-2026-11-08). Los resultados de HU06 a HU08 y el análisis de desempeño siguen pendientes. Las pruebas de HU03 y HU04, entregadas en el Sprint 1, están en el [informe de integración del 31 de octubre de 2026](Resultados-de-Pruebas-2026-10-31).

<a id="desempeno"></a>

## Desempeño

La iteración pide, para las historias de las iteraciones 1 y 2, evitar los errores *Application Not Responding* (ANR) con hilos o corrutinas, aplicar microoptimizaciones, reducir el consumo de memoria y perfilar la app en al menos tres dispositivos.

| Criterio de evaluación | Puntos | Dónde verlo |
| :--- | :---: | :--- |
| La aplicación evidencia el uso de buenas prácticas para evitar ANRs | 10 | [Concurrencia para evitar ANR](Concurrencia-y-Microoptimizaciones#1-concurrencia-para-evitar-anr): flujo de una consulta, prácticas aplicadas con su ubicación en el código y cómo se verifican |
| La aplicación evidencia el uso de micro-optimizaciones | 5 | [Microoptimizaciones](Concurrencia-y-Microoptimizaciones#2-microoptimizaciones): las del diseño de la app, las corregidas con Lint y las de la revisión contra el capítulo 12 |
| La wiki incluye un detalle de las micro-optimizaciones realizadas | 3 | [Microoptimizaciones](Concurrencia-y-Microoptimizaciones#2-microoptimizaciones) y [Análisis con Android Lint](Concurrencia-y-Microoptimizaciones#3-análisis-con-android-lint), con los avisos antes y después |
| La estrategia de pruebas incluye la descripción del análisis de desempeño | 3 | [Estrategia de pruebas, sección 7](Estrategia-de-Pruebas-Sprint-2#7-análisis-de-desempeño) |

## Entregables

| Entregable | Enlace |
| :--- | :--- |
| APK listo para instalar | Pendiente del sprint |
| README con setup y dependencias | [README](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12#readme) |
| Documentos de diseño y arquitectura | Pendiente del sprint |
| Estrategia de pruebas | [Estrategia de pruebas del Sprint 2](Estrategia-de-Pruebas-Sprint-2) |
| Inventario de pruebas | Pendiente del sprint |
| Scripts de prueba | Pendiente del sprint |
| Reportes de defectos | Pendiente del sprint |
| Análisis de desempeño: CPU y memoria | Pendiente del sprint |
| Análisis estático y dinámico | Análisis estático: [Análisis con Android Lint](Concurrencia-y-Microoptimizaciones#3-análisis-con-android-lint) |

## Reuniones

| Semana | Evidencia (acta o video) |
| :---: | :--- |
| 5 | [Acta semana 5](Acta-Semana-5) |
| 6 | [Acta semana 6](Acta-Semana-6) |

<a id="retroalimentacion"></a>

## 💬 Retroalimentación de Uniandes

| Fecha | Comentario | Acción | Issue |
| :--- | :--- | :--- | :--- |
| | | | |

<a id="retrospectiva"></a>

## 🔁 Retrospectiva

| ¿Qué salió bien? | ¿Qué podemos mejorar? | Acciones para el siguiente sprint |
| :--- | :--- | :--- |
| | | |
