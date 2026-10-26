# Acta de reunión de la semana 3

| Campo | Detalle |
| :--- | :--- |
| Proyecto | Vinilos móvil - MISW4203 - Grupo 12 |
| Fecha | Miércoles 21 de octubre de 2026, 9:00 p. m. (GMT-5) |
| Modalidad | Reunión virtual en Google Meet (sesión grabada) |
| Etapa | Sprint 1, semana 3 - ceremonia de planeación |
| Asistentes | Diego Alejandro Buitrago Quintero; Guerel García Quispe; Juan Diego Bolaños Peña; William Hamer Patarroyo |

**Objetivo:** planear el Sprint 1: revisar los entregables de la iteración, confirmar el alcance y los responsables de las historias de usuario, y definir la arquitectura base, la estrategia de pruebas, el flujo de integración y la configuración del proyecto Android.

**Resultado:** se aprobó el alcance del Sprint 1 y se acordaron la estrategia de integración con *Squash and merge*, el SDK mínimo (API 24), la arquitectura MVVM como base común y los responsables de pruebas, QA y documentación. Cada integrante inicia el desarrollo de sus historias.

## 1. Integrantes del equipo

| # | Nombre completo | GitHub |
| :---: | :--- | :--- |
| 1 | Diego Alejandro Buitrago Quintero | [@diegobuit](https://github.com/diegobuit) |
| 2 | Guerel García Quispe | [@guerelgq](https://github.com/guerelgq) |
| 3 | Juan Diego Bolaños Peña | [@juandiego-uniandes](https://github.com/juandiego-uniandes) |
| 4 | William Hamer Patarroyo | [@willihamer](https://github.com/willihamer) |

**Evidencia de la sesión:** captura de Google Meet con los cuatro integrantes conectados (miércoles 21 de octubre de 2026, 9:05 p. m.).

<img src="images/actas/semana-3-meet.png" width="800" alt="Captura de la reunión de la semana 3 en Google Meet con los cuatro integrantes">

## 2. Desarrollo de la reunión y participación

| Integrante | Aporte a la reunión |
| :--- | :--- |
| Diego Buitrago | Repasó los entregables de la iteración (retrospectiva, coevaluación y evidencia de la planeación con el tablero actualizado). Presentó el esquema de arquitectura inicial basado en MVVM para unificar los criterios de desarrollo y asumió la estrategia de pruebas en la wiki. Participó en la definición del tipo de *merge*. |
| Juan Diego Bolaños | Compartió pantalla para revisar los entregables del curso. Propuso documentar la arquitectura en la wiki con diagramas de clases, paquetes y componentes a medida que se construyan las historias, y propuso el rol de QA final. Tomó la HU02 y asumió la estructura base del proyecto Android y el acta de la reunión. |
| Hamer Patarroyo | Repasó los entregables de la iteración y explicó los tipos de *merge* disponibles en GitHub. Mostró la estructura del proyecto en Android Studio con Kotlin y la plantilla *Empty Activity*, con las vistas definidas en código (Jetpack Compose). Analizó el soporte de Android 5.0/5.1 (API 21) y propuso trabajar con API 24 o superior. |
| Guerel García | Participó en la definición del tipo de *merge* y en el análisis del SDK mínimo. Tomó la HU01 y asumió el QA final: la verificación integral de los flujos antes de la demostración y la actualización del README de instalación. |

<a id="planeacion-sprint-1"></a>

## 3. Planeación del Sprint 1

**Duración:** lunes 19 de octubre al domingo 1 de noviembre de 2026 (semanas 3 y 4).

**Objetivo del sprint:** entregar HU01 y HU02 sobre la arquitectura base de la aplicación (red, repositorio, ViewModel y caché), con sus pruebas manuales y E2E en Espresso.

| ID | Historia | Puntos | Responsable |
| :---: | :--- | :---: | :--- |
| HU01 | Consultar catálogo de álbumes | 5 | Guerel García |
| HU02 | Consultar detalle de un álbum | 5 | Juan Diego Bolaños |
| | **Total del sprint** | **10** | |

Además de las historias, el sprint incluye las tareas transversales de arquitectura base, pruebas, documentación, retrospectiva y release (TR-01 a TR-06, TR-10 y TR-19), descritas en el [backlog de producto](Backlog-de-Producto#transversales-sprint-1). Se ratificó la HU03 para Hamer Patarroyo en el Sprint 2, según el backlog.

**Inicio del desarrollo:** a partir de esta reunión cada integrante empieza sus historias en una rama `feature/HUxx-descripcion` creada desde `develop`, sobre la estructura base del proyecto, y mantiene el estado de sus issues al día en el [tablero](https://github.com/users/willihamer/projects/5).

## 4. Decisiones y acuerdos

El marco de trabajo del equipo está documentado en el [contrato de la semana 1](Acta-Semana-1#2-acuerdos-y-compromisos-del-equipo) y en [Equipo y acuerdos](Equipo-y-Acuerdos). Los siguientes acuerdos corresponden al Sprint 1.

1. **Integración con *Squash and merge*.** Conforme a la indicación del equipo docente, los Pull Requests se integran con *Squash and merge* para consolidar los commits de cada rama en un único commit en la rama de destino. La opción se habilita en la configuración del repositorio.
2. **SDK mínimo en API 24.** Se evaluó el soporte de Android 5.0/5.1 Lollipop (API 21) y se descartó porque es una versión obsoleta y no está disponible en el administrador de dispositivos de Android Studio. El equipo decidió quedarse con **API 24 (Android 7.0) o superior** como `minSdk`.
3. **Arquitectura MVVM como base común.** El desarrollo de todas las historias parte del esquema MVVM compartido, con la organización prevista en Repository y Service Adapter.
4. **Proyecto base antes del desarrollo de las HU.** La estructura inicial del proyecto Android (Kotlin, plantilla *Empty Activity*) se sube al repositorio antes del fin de semana para que el equipo pueda trabajar localmente.
5. **Estrategia de pruebas.** Las historias se validan con pruebas manuales y pruebas automatizadas E2E con Espresso contra la API, registradas en el inventario de pruebas.
6. **Documentación de arquitectura.** El diseño arquitectónico se documenta en la wiki con diagramas de clases, paquetes y componentes, a medida que se construyen las historias.
7. **QA final.** Antes de la demostración se hace una verificación integral de los flujos de la aplicación y se actualiza el README de instalación.

## 5. Seguimiento y tareas asignadas

Compromisos para el Sprint 1:

| Responsable | Compromiso | Resultado esperado |
| :--- | :--- | :--- |
| Juan Diego Bolaños | Crear la estructura base del proyecto Android con la arquitectura compartida (TR-01) | Proyecto Kotlin con `minSdk` 24 disponible en el repositorio para el desarrollo local. |
| Juan Diego Bolaños | Desarrollar la HU02 - Consultar detalle de un álbum | Historia implementada con sus pruebas, integrada a `develop` por PR. |
| Juan Diego Bolaños | Elaborar y publicar el acta de la semana 3 con la planeación del sprint | Evidencia de la reunión y de la planeación accesible desde la bitácora y el Sprint 1. |
| Juan Diego Bolaños | Documentar la arquitectura en la wiki | Diagramas de clases, paquetes y componentes en la sección de [arquitectura del Sprint 1](Sprint-1#arquitectura). |
| Guerel García | Desarrollar la HU01 - Consultar catálogo de álbumes | Historia implementada con sus pruebas, integrada a `develop` por PR. |
| Guerel García | Habilitar *Squash and merge* en la configuración del repositorio | Pull Requests integrados con un único commit por rama. |
| Guerel García | QA final y README de instalación | Flujos verificados antes de la demostración y README actualizado. |
| Diego Buitrago | Redactar la estrategia de pruebas en la wiki | Pruebas manuales y automatizadas con Espresso documentadas en la sección de [estrategia de pruebas](Sprint-1#estrategia-de-pruebas). |
| Hamer Patarroyo | Configurar el SDK mínimo en API 24 y sustentar la decisión | Configuración de Gradle con `minSdk` 24 y justificación disponible para el equipo docente si se requiere. |
| Todos | Mantener el tablero al día | Issues del Sprint 1 con su estado real en el [tablero](https://github.com/users/willihamer/projects/5). |

Los compromisos anteriores registran el trabajo acordado durante la reunión. Su avance se consulta en el [tablero](https://github.com/users/willihamer/projects/5) y en el [Sprint 1](Sprint-1).

## 6. Documentos relacionados

- [Sprint 1](Sprint-1)
- [Backlog de producto](Backlog-de-Producto)
- [Equipo y acuerdos](Equipo-y-Acuerdos)
- [Acta de semana 1](Acta-Semana-1)
- [Acta de semana 2](Acta-Semana-2)
