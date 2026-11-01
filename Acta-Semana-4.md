# Acta de reunión de la semana 4

| Campo | Detalle |
| :--- | :--- |
| Proyecto | Vinilos móvil - MISW4203 - Grupo 12 |
| Fecha | Viernes 30 de octubre de 2026, 8:00 p. m. (GMT-5) |
| Modalidad | Reunión virtual en Google Meet (sesión transcrita y con notas automáticas) |
| Etapa | Sprint 1, semana 4 - seguimiento y cierre del sprint |
| Asistentes | Diego Alejandro Buitrago Quintero; Guerel García Quispe; Juan Diego Bolaños Peña; William Hamer Patarroyo |

**Objetivo:** revisar el avance de las historias del Sprint 1, contrastar la retroalimentación del avance con la rúbrica y repartir las tareas de cierre: integración, release, APK, documentación y evidencias.

**Resultado:** HU01, HU03 y HU04 estaban terminadas y Guerel estaba terminando la HU02. El equipo repasó criterio por criterio la retroalimentación del avance (25,5 / 100) y asignó un responsable a cada pendiente para entregar el sprint completo.

## 1. Integrantes del equipo

| # | Nombre completo | GitHub |
| :---: | :--- | :--- |
| 1 | Diego Alejandro Buitrago Quintero | [@diegobuit](https://github.com/diegobuit) |
| 2 | Guerel García Quispe | [@guerelgq](https://github.com/guerelgq) |
| 3 | Juan Diego Bolaños Peña | [@juandiego-uniandes](https://github.com/juandiego-uniandes) |
| 4 | William Hamer Patarroyo | [@willihamer](https://github.com/willihamer) |

**Evidencia de la sesión:** notas de la reunión generadas por Google Meet, con los cuatro integrantes invitados, la transcripción y el resumen de los temas tratados (viernes 30 de octubre de 2026).

<img src="images/actas/semana-4-notas.png" width="700" alt="Notas de Google Meet de la reunión de la semana 4 con los integrantes invitados, la transcripción y el resumen">

## 2. Desarrollo de la reunión y participación

| Integrante | Aporte a la reunión |
| :--- | :--- |
| Diego Buitrago | Condujo la revisión de la retroalimentación del avance frente a la rúbrica. Informó que la HU04 estaba terminada y que había probado en conjunto las historias integradas. Reportó que en un emulador con una versión reciente de Android la app no se conectaba al backend, mientras que en el emulador con Android 7 (API 24) funcionaba bien. Señaló que la navegación entre historias debía quedar conectada, por ejemplo del detalle de artista al detalle de álbum. Asumió la retrospectiva con el aporte de cada integrante y la retroalimentación de Inception y del Sprint 1. |
| Juan Diego Bolaños | Informó que la HU01 estaba terminada. La tomó por seguir el orden del backlog aunque tenía asignada la HU02, y acordó el cambio con Guerel. Preguntó si alguien había tenido que ajustar la arquitectura a los patrones vistos en clase. Propuso hacer una revisión de QA al terminar las historias y reportar como defecto la navegación pendiente entre detalles. Asumió el acta con Hamer y la entrega de la transcripción para la retroalimentación. |
| Hamer Patarroyo | Informó que la HU03 estaba terminada y que no tuvo que cambiar la arquitectura común. Confirmó que sus pruebas quedaron con Espresso y que el backend del equipo se estaba usando en local. Asumió el acta con Juan Diego. |
| Guerel García | Informó que estaba terminando la HU02 y que la completaría al día siguiente. Como último en integrar, asumió la rama `release`, el paso a `main` con la etiqueta y el APK, y la revisión de la entrega contra los criterios de evaluación. También asumió el diseño arquitectónico, el despliegue de BackVynils en la nube y la publicación de los resultados de pruebas. |

## 3. Avance del Sprint 1

El Sprint 1 estaba planeado para dos historias, la HU01 y la HU02 (ver la [planeación de la semana 3](Acta-Semana-3#planeacion-sprint-1)). Como el equipo tenía capacidad, decidió desarrollar **cuatro historias, una por integrante**, y adelantar la HU03 y la HU04 del Sprint 2.

| ID | Historia | Puntos | Responsable | Estado en la reunión |
| :---: | :--- | :---: | :--- | :--- |
| HU01 | Consultar catálogo de álbumes | 5 | Juan Diego Bolaños | Terminada ([PR #76](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/76)) |
| HU02 | Consultar detalle de un álbum | 5 | Guerel García | En desarrollo; se completó el 31 de octubre ([PR #79](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/79)) |
| HU03 | Consultar listado de artistas | 3 | Hamer Patarroyo | Terminada ([PR #77](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/77)) |
| HU04 | Consultar detalle de un artista | 5 | Diego Buitrago | Terminada ([PR #78](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/78)) |
| | **Total** | **18** | | |

**Cambio de responsables entre HU01 y HU02.** En la planeación, la HU01 era de Guerel y la HU02 de Juan Diego. Juan Diego desarrolló la HU01 junto con la estructura base del proyecto, y Guerel tomó la HU02. Los issues de ambas historias se reasignaron en el [backlog del equipo en GitHub](https://github.com/users/willihamer/projects/5).

**Arquitectura.** Nadie tuvo que cambiar la arquitectura común (MVVM, Repository y Service Adapter) para construir su historia.

## 4. Revisión de la retroalimentación del avance

El equipo revisó la [retroalimentación del avance](Sprint-1#retroalimentacion) criterio por criterio. La causa principal de la nota fue que en la fecha de revisión `main` solo tenía el commit inicial: el código estaba en `develop` y aún no había release. Los puntos revisados fueron:

- **Entrega:** no había APK en el repositorio, la versión no estaba etiquetada como release y el código no estaba en la rama principal.
- **Evidencia de reuniones:** faltaban las actas de las semanas 3 y 4.
- **Retrospectiva de Inception:** no mostraba el aporte de cada integrante, así que no evidenciaba una valoración en grupo.
- **Documentación:** faltaba el diseño arquitectónico en la wiki. La estrategia de pruebas obtuvo la nota completa.
- **Diseño y construcción:** sin código en `main` no se pudieron evaluar los patrones MVVM, Repository y Service Adapter, el consumo de la API ni las historias implementadas.
- **Calidad:** faltaba implementar las pruebas automatizadas con Espresso y reportar sus resultados.

## 5. Decisiones y acuerdos

1. **Cuatro historias en el Sprint 1.** Por la capacidad del equipo, el sprint entrega HU01 a HU04, una por integrante, en lugar de las dos planeadas.
2. **Flujo de release.** Lo integrado en `develop` pasa a una rama `release` y de ahí a `main`, donde se etiqueta la versión y se publica el APK. Lo hace Guerel, que es el último en integrar, siguiendo las instrucciones del curso.
3. **QA integral antes de la entrega.** Se prueba el flujo completo entre historias y se conectan las navegaciones que dependen de otra historia, como la del detalle de artista al detalle de álbum.
4. **Backlog al día.** Cada integrante pasa a *Done* en el [backlog del equipo en GitHub](https://github.com/users/willihamer/projects/5) (GitHub Projects) los issues de sus historias terminadas, para que el movimiento del backlog sea visible.
5. **Retrospectiva con el aporte de cada integrante.** La retrospectiva de Inception se rehace y la del Sprint 1 se elabora con un resumen general y el aporte de cada integrante.
6. **Backend en la nube.** El backend desplegado por el curso estaba caído, y depender de que el evaluador levante BackVynils en local es un riesgo. Guerel evalúa desplegarlo en la nube y apuntar la app a esa URL, manteniendo la opción local.
7. **Pruebas y defectos.** Cada historia queda con sus pruebas Espresso. Al final se ejecuta la suite completa, se publican los resultados en la wiki y los defectos se reportan como issues con label `bug`.

## 6. Seguimiento y tareas asignadas

| Responsable | Compromiso | Estado al 31 de octubre |
| :--- | :--- | :--- |
| Guerel García | Terminar la HU02 y conectar la navegación entre historias | Integrada en [PR #79](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/79). |
| Guerel García | Rama `release`, paso a `main`, etiqueta y APK, revisados contra la rúbrica | [Release v1.0.0](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/releases/tag/v1.0.0) con el APK. |
| Guerel García | Diseño arquitectónico en la wiki | [Diseño de arquitectura](Dise%C3%B1o-de-Arquitectura). |
| Guerel García | Desplegar BackVynils en la nube y actualizar la URL de la app | Backend en Google Cloud Run, documentado en el [README](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12#readme). |
| Guerel García | Ejecutar la suite de pruebas y publicar los resultados | [Resultados de pruebas del 31 de octubre](Resultados-de-Pruebas-2026-10-31). |
| Diego Buitrago | Rehacer la retrospectiva de Inception con el aporte de cada integrante | [Retrospectiva de Inception](Inception#-retrospectiva-de-inception). |
| Diego Buitrago | Retroalimentación y retrospectiva del Sprint 1 | [Retroalimentación](Sprint-1#retroalimentacion) y [retrospectiva](Sprint-1#retrospectiva) del Sprint 1. |
| Juan Diego Bolaños | Pasar la transcripción de la reunión a Diego para la retroalimentación | Entregada. |
| Juan Diego Bolaños y Hamer Patarroyo | Elaborar y publicar el acta de la semana 4 | Esta acta. |
| Todos | Pasar a *Done* los issues de sus historias | Issues de TR-01 a TR-06, TR-10 y HU01 cerrados; HU01 y HU02 reasignados según el cambio de responsables. |

## 7. Documentos relacionados

- [Sprint 1](Sprint-1)
- [Acta de semana 3](Acta-Semana-3)
- [Backlog de producto](Backlog-de-Producto)
- [Equipo y acuerdos](Equipo-y-Acuerdos)
