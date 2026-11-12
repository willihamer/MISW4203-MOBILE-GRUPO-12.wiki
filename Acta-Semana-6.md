# Acta de reunión de la semana 6

| Campo | Detalle |
| :--- | :--- |
| Proyecto | Vinilos móvil - MISW4203 - Grupo 12 |
| Fecha | Miércoles 11 de noviembre de 2026, 8:00 p. m. (GMT-5) |
| Modalidad | Reunión virtual en Google Meet (sesión transcrita y con notas automáticas) |
| Etapa | Sprint 2, semana 6 - seguimiento y cierre del sprint |
| Asistentes | Diego Alejandro Buitrago Quintero; Guerel García Quispe; Juan Diego Bolaños Peña; William Hamer Patarroyo |

**Objetivo:** revisar la nota del Sprint 1 para no repetir los errores en el Sprint 2, confirmar el estado de HU05 a HU08 y repartir los pendientes de la entrega del domingo 15 de noviembre a las 11:59 p. m.

**Resultado:** HU05, HU07 y HU08 están integradas en `develop`, y la HU06 está en desarrollo. La app ya funciona desde Android 5.0 Lollipop (`minSdk` 21). El equipo identificó dónde perdió puntos en el Sprint 1 y asignó un responsable a cada corrección. También repartió las tareas de memoria, concurrencia, Lint, perfilamiento, gráficas del sprint y reporte de defectos.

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
| Juan Diego Bolaños | Condujo la reunión con el resumen de la nota del Sprint 1 y de lo que hay que cuidar en el Sprint 2. Recordó la fecha de entrega y la autoevaluación y coevaluación pendientes. Recordó que todo defecto encontrado se reporta como issue. Asumió el perfilamiento en tres dispositivos, las buenas prácticas de memoria, la gráfica de velocidad y la reflexión de la estimación del Sprint 1, la búsqueda y el reporte de defectos, el release del Sprint 2 y esta acta. Desarrolla la HU06. |
| Guerel García | Reconoció que los diagramas de arquitectura no siguieron la notación UML y asumió actualizarlos. Explicó que el APK se genera al publicar el release y asumió revisar que la configuración siga funcionando con el cambio de `minSdk`. Su HU05 está integrada en `develop`. |
| Diego Buitrago | Informó que bajó el `minSdk` a 21 y compartió el emulador Nexus 5 con Android 5 para que cada integrante pruebe su historia. Propuso que la arquitectura conserve la estructura detallada del documento anterior. Señaló que la concurrencia con corrutinas ya está implementada y que falta documentarla en la wiki. Asumió documentar la concurrencia y las microoptimizaciones, y elaborar el burndown. Su HU08 está integrada en `develop`. |
| Hamer Patarroyo | Explicó que ANR significa *Application Not Responding* y que en Kotlin se evita con concurrencia. Aclaró que en este proyecto no se usa SonarQube, pero sí Lint, y asumió la revisión con Lint. Propuso repartir memoria y concurrencia entre Juan Diego y Diego, y llevó la nota de los responsables. Su HU07 está integrada en `develop`. |

## 3. Revisión de la nota del Sprint 1

El equipo revisó dónde perdió puntos en el [Sprint 1](Sprint-1#retroalimentacion) y qué hacer en el Sprint 2:

| Tema | Qué pasó en el Sprint 1 | Qué se hace en el Sprint 2 | Responsable |
| :--- | :--- | :--- | :--- |
| Arquitectura | Se perdieron puntos en tres criterios. El diagrama de paquetes no sigue la notación UML, y la notación no está explicada. El diagrama de componentes está desactualizado y no muestra el ViewModel. | Actualizar los diagramas en UML, explicar la notación y conservar la estructura detallada del documento anterior. | Guerel |
| Android 5.0 (API 21) | La app no corría desde Android L porque el `minSdk` era 24. | `minSdk` 21 integrado con el [PR #91](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/91). Cada integrante prueba su historia en el emulador Nexus 5. | Diego y todos |
| Patrones | Los ViewModels dependen de las implementaciones de los repositorios. | Crear una interfaz para cada repositorio con su implementación. El ViewModel y su *factory* usan la interfaz, y cada uno registra lo suyo en el `AppContainer` sin pisar al resto. | Todos |
| GitFlow | Los PR #88 y #89 se integraron sin la revisión de un compañero, y el #89 con *merge commit* en lugar de *Squash and merge*. | Cada PR se integra solo con la aprobación de un compañero y con *Squash and merge*. | Todos |
| Defectos | No se reportaron defectos como issues, y la rúbrica dio cero en ese criterio. | Todo defecto encontrado se reporta como issue con label `bug` antes de corregirlo. Cada integrante busca y reporta uno o dos, en su historia o en otras. | Todos |
| Tablero | Sin cambios. | Cada integrante mueve sus tarjetas en el [backlog del equipo en GitHub](https://github.com/users/willihamer/projects/5). | Todos |

Lo que salió bien en el Sprint 1 fue el APK, el release en `main`, las actas, la retrospectiva y la estrategia de pruebas.

## 4. Estado del Sprint 2

| ID | Historia | Puntos | Responsable | Estado en la reunión |
| :---: | :--- | :---: | :--- | :--- |
| HU05 | Consultar listado de coleccionistas | 3 | Guerel García | Integrada en `develop` ([PR #88](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/88)) y documentada en [Pruebas de HU05](Pruebas-HU05). Completa las cinco historias exigidas. |
| HU06 | Consultar detalle de un coleccionista | 5 | Juan Diego Bolaños | En desarrollo. Reutiliza el modelo y el repositorio de coleccionistas de la HU05. |
| HU07 | Crear un álbum | 8 | Hamer Patarroyo | Integrada en `develop` ([PR #89](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/89)). |
| HU08 | Asociar tracks a un álbum | 5 | Diego Buitrago | Integrada en `develop` ([PR #90](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/90)). |
| | **Total** | **21** | | |

**Android 5.0 Lollipop.** Con el [PR #91](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/91), la app quedó con `minSdk` 21. Algunas pruebas E2E fallaron por los ajustes de pantalla de ese PR, y se corrigieron para pantallas pequeñas. Cada integrante verifica que su historia siga funcionando en el emulador Nexus 5 con Android 5.

**Estrategia de pruebas.** La [estrategia de pruebas del Sprint 2](Estrategia-de-Pruebas-Sprint-2) cubre HU01 a HU08, la regresión y el análisis de desempeño.

## 5. Desempeño: memoria, concurrencia, microoptimizaciones y perfilamiento

La iteración pesa mucho en la nota del Sprint 2, por lo que el equipo repasó lo que pide:

- **Buenas prácticas de memoria y ANR.**
  - Ejecutar con corrutinas, fuera del hilo principal.
  - Usar cachés.
  - Liberar el *binding* en `onDestroyView`.
  - Cargar las imágenes con Glide en tamaños adecuados.
  - La concurrencia con corrutinas ya está implementada; falta documentarla. Las buenas prácticas de memoria sí requieren cambios en el código, como guardar en caché las imágenes.
- **Microoptimizaciones.** Corregir lo que reporte el análisis estático y documentar en la wiki, con el enlace, qué se corrigió. El proyecto no usa SonarQube; el análisis se hace con Android Lint.
- **Perfilamiento.** Usar Android Studio Profiler para medir la CPU sobre las historias, en al menos tres dispositivos. Se usarán dos dispositivos Android físicos y un emulador; si no hay dispositivos físicos, se usan tres emuladores diferentes.

## 6. Decisiones y acuerdos

1. **Arquitectura en UML.** Guerel actualiza los diagramas de paquetes y de componentes con notación UML y la explica, conservando la estructura del documento anterior.
2. **Android 5.0 como mínimo.** La app se mantiene con `minSdk` 21 y cada historia se prueba en el emulador Nexus 5.
3. **Repositorios por interfaz.** Los ViewModels y sus *factories* dependen de interfaces de repositorio, no de las implementaciones.
4. **PR con revisión y *Squash and merge*.** Ningún PR se integra sin la aprobación de un compañero.
5. **Defectos como issues.** Todo defecto encontrado se reporta como issue con label `bug` antes de corregirlo.
6. **Desempeño repartido.**
   - Juan Diego: buenas prácticas de memoria y perfilamiento.
   - Diego: documentación de concurrencia y microoptimizaciones.
   - Hamer: revisión con Lint.
7. **Gráficas del Sprint 1 en la wiki.** La gráfica de velocidad, el burndown y la reflexión de la estimación del Sprint 1 debían estar en la wiki y aún faltan.
8. **Release del Sprint 2.** Juan Diego publica el release cuando integre la HU06. La Action genera el APK y lo adjunta al release.

## 7. Seguimiento y tareas asignadas

| Responsable | Compromiso | Estado al 11 de noviembre |
| :--- | :--- | :--- |
| Juan Diego Bolaños | Terminar e integrar la HU06 | Issues #49 a #54 en curso. |
| Juan Diego Bolaños | Buenas prácticas de memoria en el código | Por hacer. |
| Juan Diego Bolaños | Perfilamiento de CPU con Android Studio Profiler en dos dispositivos físicos y un emulador | Por hacer. |
| Juan Diego Bolaños | Gráfica de velocidad, reflexión de la estimación y retroalimentación del Sprint 1 en la wiki | Por hacer. |
| Juan Diego Bolaños | Buscar y reportar defectos como issues | Por hacer. |
| Juan Diego Bolaños | Release del Sprint 2 con el APK | Al integrar la HU06. |
| Juan Diego Bolaños | Elaborar y publicar el acta de la semana 6 | Esta acta. |
| Guerel García | Actualizar los diagramas de arquitectura con notación UML | Por hacer. |
| Guerel García | Verificar la generación del APK con el cambio de `minSdk` | Por hacer. |
| Diego Buitrago | Documentar en la wiki la concurrencia y las microoptimizaciones | Por hacer. |
| Diego Buitrago | Burndown del Sprint 1 en la wiki | Por hacer. |
| Hamer Patarroyo | Revisión del código con Lint | Por hacer. |
| Todos | Probar cada historia en el emulador Nexus 5 con Android 5 | Por hacer. |
| Todos | Repositorios por interfaz en sus historias | Por hacer. |
| Todos | Autoevaluación y coevaluación en el curso | Individual. Quien no la haya hecho, la completa. |
| Todos | Mover las tarjetas en el backlog y revisar los PR con *Squash and merge* | Permanente. |

## 8. Documentos relacionados

- [Sprint 2](Sprint-2)
- [Acta de semana 5](Acta-Semana-5)
- [Estrategia de pruebas del Sprint 2](Estrategia-de-Pruebas-Sprint-2)
- [Backlog de producto](Backlog-de-Producto)
- [Equipo y acuerdos](Equipo-y-Acuerdos)
