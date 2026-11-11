# 🧪 Estrategia de pruebas — Sprint 2

Estrategia de pruebas continuas de la iteración 2 de **Vinilos móvil**. Mantiene la estrategia del [Sprint 1](Estrategia-de-Pruebas-Sprint-1), basada en **pruebas E2E manuales** y **pruebas E2E automatizadas con Espresso**, y la amplía a las historias **HU01 a HU08**. Este sprint suma tres frentes: probar las funcionalidades nuevas, asegurar con **pruebas de regresión** que no se dañe lo que ya funciona y **perfilar el desempeño** de la app en dispositivos físicos. Forma parte de la sección [Sprint 2](Sprint-2#estrategia-de-pruebas).

| | |
| :--- | :--- |
| **Sprint** | Sprint 2 · lunes 2 al domingo 15 de noviembre de 2026 (semanas 5 y 6) |
| **Historias bajo prueba** | **Regresión:** HU01 Catálogo de álbumes · HU02 Detalle de álbum · HU03 Listado de artistas · HU04 Detalle de artista. **Nuevas:** HU05 Listado de coleccionistas · HU06 Detalle de coleccionista · HU07 Crear álbum · HU08 Asociar tracks a un álbum |
| **Herramientas** | Espresso (`espresso-core`, `espresso-contrib` e *idling resources*) con AndroidX Test y JUnit 4, MockWebServer, pruebas unitarias JVM, Android Lint y Android Studio Profiler |
| **Responsable de la estrategia** | Diego Buitrago (ver [acta de la semana 5](Acta-Semana-5#6-decisiones-y-acuerdos)) |
| **Relacionado** | [Estrategia del Sprint 1](Estrategia-de-Pruebas-Sprint-1) · [Backlog](Backlog-de-Producto) · [Diseño por historia](Diseno-por-Historia) · [Diseño de arquitectura](Dise%C3%B1o-de-Arquitectura) · [Pruebas de HU05](Pruebas-HU05) · [Defectos reportados](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=label%3Abug) |

**Contenido:** [1. Aplicación bajo pruebas](#1-aplicación-bajo-pruebas) · [2. Contexto](#2-contexto-de-la-estrategia-de-pruebas) · [3. TNT](#3-tnt-técnicas-niveles-y-tipos-de-pruebas) · [4. Distribución de esfuerzo](#4-distribución-de-esfuerzo) · [5. Diseño de las pruebas](#5-diseño-de-las-pruebas) · [6. Implementación con Espresso](#6-implementación-con-espresso) · [7. Análisis de desempeño](#7-análisis-de-desempeño) · [8. Defectos y resultados](#8-gestión-de-defectos-y-reporte-de-resultados) · [9. Riesgos](#9-riesgos-y-supuestos) · [10. Artefactos](#10-artefactos-de-prueba)

---

## 1. Aplicación bajo pruebas

### 1.1 Nombre

Vinilos móvil (`co.edu.uniandes.vinilos`), aplicación Android nativa en Kotlin del grupo 12 (MISW4203).

### 1.2 Versión

La versión que se etiqueta como release del Sprint 2 sobre la rama `main` (tarea [TR-14](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/26)). Parte del [release v1.0.0](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/releases/tag/v1.0.0) del Sprint 1, que contiene HU01 a HU04. La app compila con `targetSdk` 37 y debe ejecutarse desde **Android 5.0 Lollipop (API 21)**, como exige el curso. Durante el sprint las pruebas corren sobre `develop`, y antes del etiquetado sobre `release`.

### 1.3 Descripción

Vinilos es un catálogo de álbumes, artistas y coleccionistas de música. La versión móvil replica la funcionalidad de la versión web y consume la API REST **BackVynils** (NestJS con PostgreSQL), que no se modifica. La app sigue el patrón **MVVM** con **Repository** y **Service Adapter**. Su interfaz está construida con **layouts XML y Fragments**, con View Binding y Navigation Component. Por eso las pruebas usan directamente los selectores clásicos de Espresso (`onView(withId(...))`), como en el codelab del curso.

En este sprint las pruebas verifican tres cosas: que el visitante consulte coleccionistas y su detalle, que el coleccionista cree álbumes y les agregue tracks, y que las historias del Sprint 1 sigan funcionando igual.

### 1.4 Funcionalidades core

**Historias del Sprint 1 (regresión)**

**Funcionalidad 1 — HU01 Consultar catálogo de álbumes** (5 puntos · Juan Diego Bolaños).
Lista de álbumes con portada, nombre, artista y año según `GET /albums`, búsqueda, filtro por género, estados de carga, vacío y error con reintento, y navegación al detalle.

**Funcionalidad 2 — HU02 Consultar detalle de un álbum** (5 puntos · Guerel García).
Portada, nombre, fecha, género, sello y descripción según `GET /albums/{id}`, artistas y tracks, mensaje de álbum sin tracks y regreso al catálogo.

**Funcionalidad 3 — HU03 Consultar listado de artistas** (3 puntos · Hamer Patarroyo).
Músicos y bandas combinados desde `GET /musicians` y `GET /bands`, con imagen, nombre y tipo, búsqueda y filtro por tipo.

**Funcionalidad 4 — HU04 Consultar detalle de un artista** (5 puntos · Diego Buitrago).
Imagen, nombre, descripción y fecha de nacimiento o de creación según `GET /musicians/{id}` o `GET /bands/{id}`, álbumes del artista y, para bandas, sus integrantes.

**Historias nuevas**

**Funcionalidad 5 — HU05 Consultar listado de coleccionistas** (3 puntos · Guerel García).
Lista de coleccionistas con nombre y correo según `GET /collectors`, búsqueda por nombre, estados de carga, vacío y error, y navegación al coleccionista seleccionado.

**Funcionalidad 6 — HU06 Consultar detalle de un coleccionista** (5 puntos · Juan Diego Bolaños).
Nombre, teléfono y correo según `GET /collectors/{id}`, artistas favoritos y álbumes de su colección según `GET /collectors/{id}/albums`.

**Funcionalidad 7 — HU07 Crear un álbum** (8 puntos · Hamer Patarroyo).
Formulario del coleccionista con nombre, portada, fecha, descripción, género y sello, todos obligatorios. Valida cada campo, envía `POST /albums`, confirma la creación y muestra el álbum nuevo en el catálogo.

**Funcionalidad 8 — HU08 Asociar tracks a un álbum** (5 puntos · Diego Buitrago).
Formulario del coleccionista, desde el detalle del álbum, con nombre y duración en formato `mm:ss`. Envía `POST /albums/{id}/tracks` y muestra el track en el detalle.

**Fuera del alcance de este sprint:** la accesibilidad y las pruebas de reconocimiento (Sprint 3) y la herramienta Kraken.

### 1.5 Diagramas y modelos

**Diagrama de arquitectura bajo prueba.** El detalle de clases, paquetes y componentes está en el [diseño de arquitectura](Dise%C3%B1o-de-Arquitectura).

```mermaid
flowchart TB
    subgraph APP["App Android (bajo prueba)"]
        V["Vista<br/>Fragments con layouts XML y View Binding"]
        VM["ViewModel<br/>LiveData de UiState: cargando · éxito · vacío · error"]
        R["Repositorio<br/>Caché en memoria y decisión red / caché"]
        SA["Service Adapter<br/>Retrofit, OkHttp y manejo de errores"]
        V -- eventos --> VM
        VM -. estado observable .-> V
        VM --> R --> SA
    end
    API[("BackVynils<br/>API REST")]
    DB[("PostgreSQL<br/>datos semilla")]
    SA -- "HTTPS / JSON" --> API --> DB
```

**Diagrama de contexto**

```mermaid
flowchart LR
    VIS["Visitante"] -->|"consulta álbumes, artistas<br/>y coleccionistas"| APP["Vinilos móvil<br/>(sistema bajo prueba)"]
    COL["Coleccionista"] -->|"crea álbumes<br/>y agrega tracks"| APP
    QA["Equipo de pruebas<br/>(manual, Espresso y Profiler)"] -->|"ejecuta escenarios<br/>y perfila"| APP
    APP -->|"GET /albums · /musicians · /bands · /collectors<br/>POST /albums · /albums/{id}/tracks"| BACK["BackVynils<br/>(API REST existente)"]
    BACK --- PG[("PostgreSQL")]
    MOCK["MockWebServer<br/>(solo en pruebas)"] -. "simula carga lenta, errores,<br/>listas vacías y escrituras" .-> APP
```

**Modelo de datos (lo que usan las historias HU01 a HU08)**

```mermaid
erDiagram
    ALBUM ||--o{ TRACK : "tiene"
    ALBUM }o--o{ PERFORMER : "interpretado por"
    PERFORMER ||--|| MUSICIAN : "es un"
    PERFORMER ||--|| BAND : "o es una"
    BAND ||--o{ MUSICIAN : "integrada por"
    COLLECTOR ||--o{ COLLECTOR_ALBUM : "colecciona"
    COLLECTOR_ALBUM }o--|| ALBUM : "es"
    COLLECTOR }o--o{ PERFORMER : "artistas favoritos"
    ALBUM {
        int id
        string name
        string cover
        date releaseDate
        string description
        string genre
        string recordLabel
    }
    TRACK {
        int id
        string name
        string duration
    }
    PERFORMER {
        int id
        string name
        string image
        string description
    }
    COLLECTOR {
        int id
        string name
        string telephone
        string email
    }
    COLLECTOR_ALBUM {
        int id
        int price
        string status
    }
```

**Modelo de GUI.** Pantallas que cubre el sprint: **P01** Selección de perfil, **P02** Catálogo de álbumes (y **P02c**, con la opción de crear del coleccionista), **P03** Detalle de álbum (y **P03c**, con la opción de agregar track), **P04** Artistas, **P05** y **P05b** Detalle de músico y de banda, **P06** Coleccionistas, **P07** Detalle de coleccionista, **P08** Crear álbum y **P09** Agregar track. El prototipo completo está en [Prototipo UX/UI](Prototipo-UX-UI) y el diseño por historia en [Diseño por historia](Diseno-por-Historia).

```mermaid
flowchart LR
    P01["P01 Selección de perfil"] -->|"Visitante"| P02["P02 Catálogo<br/>HU01"]
    P01 -->|"Coleccionista"| P02c["P02c Catálogo<br/>del coleccionista"]
    P02 -->|"toca un álbum"| P03["P03 Detalle de álbum<br/>HU02"]
    P02 -->|"pestaña Artistas"| P04["P04 Artistas<br/>HU03"]
    P04 -->|"toca un artista"| P05["P05 / P05b Detalle<br/>de artista · HU04"]
    P05 -->|"toca un álbum"| P03
    P02 -->|"pestaña Coleccionistas"| P06["P06 Coleccionistas<br/>HU05"]
    P06 -->|"toca un coleccionista"| P07["P07 Detalle de<br/>coleccionista · HU06"]
    P02c -->|"Crear álbum"| P08["P08 Crear álbum<br/>HU07"]
    P02c -->|"toca un álbum"| P03c["P03c Detalle<br/>del coleccionista"]
    P03c -->|"Agregar track"| P09["P09 Agregar track<br/>HU08"]
```

<img src="images/prototipo/P06-coleccionistas.png" width="200" alt="P06 Coleccionistas"> <img src="images/prototipo/P07-detalle-coleccionista.png" width="200" alt="P07 Detalle de coleccionista"> <img src="images/prototipo/P08-crear-album.png" width="200" alt="P08 Crear álbum"> <img src="images/prototipo/P09-agregar-track.png" width="200" alt="P09 Agregar track">

---

## 2. Contexto de la estrategia de pruebas

### 2.1 Objetivos

Los objetivos del sprint siguen el criterio SMART (específicos, medibles, alcanzables, relevantes y temporales):

**[OBJ-01]:** Implementar con Espresso, en el mismo PR de cada historia y antes del domingo 15 de noviembre de 2026, el **100 %** de los escenarios E2E de la [sección 5.4](#54-escenarios-e2e-automatizados) (60 escenarios de HU01 a HU08), con una distribución aproximada de **60 % positivos, 30 % negativos y 10 % mixtos**, de modo que cada historia tenga sus propios escenarios automatizados.

**[OBJ-02]:** Cubrir el **100 % de los criterios de aceptación** de HU01 a HU08 con al menos un escenario automatizado, verificable en la [matriz de trazabilidad](#56-trazabilidad-con-los-criterios-de-aceptación).

**[OBJ-03]:** Ejecutar la **suite de regresión completa** (todas las clases de `androidTest` y las pruebas unitarias) antes de integrar cada PR a `develop` y antes del release, con **0 escenarios de historias anteriores fallando** por un cambio nuevo.

**[OBJ-04]:** Ejecutar la suite automatizada en una **matriz de al menos tres niveles de API** (API 21, una intermedia y API 37) antes de crear el release, con el 100 % de los escenarios exitosos o con su defecto registrado.

**[OBJ-05]:** **Perfilar** cada una de las historias implementadas en **al menos tres dispositivos físicos diferentes** antes del domingo 15 de noviembre de 2026, midiendo CPU, memoria, red y fluidez según la [sección 7](#7-análisis-de-desempeño), y publicar el reporte en la wiki.

**[OBJ-06]:** Ejecutar el **100 % de los casos E2E manuales** de la [sección 5.5](#55-casos-e2e-manuales) (11 casos) y **una sesión exploratoria de 60 minutos por historia nueva**, a cargo de un integrante distinto al autor de la historia.

**[OBJ-07]:** Reportar el **100 %** de los defectos funcionales y de desempeño como *issues* con label `bug`, con pasos para reproducirlos, evidencia, dispositivo y severidad, y llegar al release con **0 defectos críticos o altos abiertos**.

### 2.2 Duración de la iteración de pruebas

La estrategia dura las **2 semanas del Sprint 2** (del 2 al 15 de noviembre de 2026) y se organiza en tres fases:

**Fase 1: preparación y regresión base (semana 5, del 2 al 8 de noviembre)**
- **Enfoque:** actualizar la estrategia, definir los escenarios y los elementos de interacción de HU05 a HU08, ejecutar la regresión de HU01 a HU04 sobre `develop` como línea base, e implementar las pruebas de las historias que se integren en la semana.
- **Responsables:** responsable de la estrategia y autores de las historias.
- **Entregables:** esta estrategia, el inventario de escenarios y las pruebas de HU05 ([Pruebas de HU05](Pruebas-HU05)).

**Fase 2: implementación y ejecución (semana 6, del 9 al 12 de noviembre)**
- **Enfoque:** implementar las pruebas de HU06, HU07 y HU08 en el PR de cada historia, correr la regresión en cada PR, ejecutar los casos manuales y las sesiones exploratorias cruzadas, y perfilar cada historia en los dispositivos físicos.
- **Responsables:** todo el equipo.
- **Entregables:** scripts en Espresso, mediciones de desempeño y defectos registrados como issues.

**Fase 3: regresión final y cierre (semana 6, del 13 al 15 de noviembre)**
- **Enfoque:** suite completa en la matriz de API, verificación de aceptación con el APK, corrección y reejecución de defectos, reporte de resultados y de desempeño, y release.
- **Responsables:** todo el equipo, artefactos de prueba y responsable del release.
- **Entregables:** reporte de resultados, reporte de desempeño, APK y release etiquetado.

**Definición de la jornada de trabajo.** El equipo trabaja con dedicación parcial, como estudiantes de maestría:
- **Trabajo sincrónico:** la reunión semanal del equipo y la sesión de cierre e integración antes del release, donde se revisan los resultados de las pruebas, las mediciones y los defectos abiertos.
- **Trabajo asincrónico:** diseño e implementación de escenarios, ejecución de pruebas, perfilamiento y reporte de defectos, coordinados por Slack, con respuesta en máximo 12 horas en días hábiles ([acuerdos del equipo](Equipo-y-Acuerdos)).

**Gestión de actividades.** Las tareas de prueba son los issues `HUxx-06` del [tablero](https://github.com/users/willihamer/projects/5), y avanzan así:
- **TO-DO:** escenario planeado.
- **Diseño:** escenarios y elementos de interacción definidos.
- **Implementación:** script en la rama `feature/HUxx-...` de la historia.
- **Integración:** PR hacia `develop`. El revisor corre la suite completa localmente, aprueba el PR y se integra con *Squash and merge*.
- **Pruebas:** ejecución en la matriz de API y perfilamiento.
- **Done:** cumple la definición de terminado.

### 2.3 Presupuesto de pruebas y recursos

**Recursos humanos.** Los cuatro integrantes del equipo, con estos roles de prueba:

| Rol | Quién | Atributos y responsabilidades |
| :--- | :--- | :--- |
| Autor de la historia | HU01 y HU06: Juan Diego Bolaños · HU02 y HU05: Guerel García · HU03 y HU07: Hamer Patarroyo · HU04 y HU08: Diego Buitrago | Implementa los escenarios de su historia, asigna los identificadores de la [sección 5.3](#53-elementos-de-interacción), ejecuta la suite completa antes de abrir el PR y perfila su historia. |
| Revisor del PR | Otro integrante, según el acuerdo de revisión por pares | Corre la suite completa localmente antes de aprobar la integración. |
| Probador manual y exploratorio | Un integrante distinto al autor de cada historia | Ejecuta los casos manuales y la sesión exploratoria, y reporta los hallazgos. |
| Perfilamiento | Los integrantes con dispositivo Android físico | Instalan el APK candidato y toman las mediciones de la [sección 7](#7-análisis-de-desempeño) en su dispositivo. |
| Responsable de la estrategia | Diego Buitrago | Mantiene la estrategia, el inventario y la trazabilidad. |
| Artefactos de prueba | Guerel García (ver [acta de la semana 5](Acta-Semana-5#6-decisiones-y-acuerdos)) | Consolida el reporte de resultados y las evidencias de ejecución. |

**Recursos computacionales.** Todas las pruebas se ejecutan en los equipos del grupo:

| Recurso | Uso |
| :--- | :--- |
| Android Studio y emuladores (AVD) | Desarrollo y ejecución de la suite en la matriz de API. |
| Tres o más teléfonos Android físicos de los integrantes | Perfilamiento de desempeño, instalación del APK y casos manuales en hardware real. |
| Backend compartido de BackVynils (HTTPS) | API con los datos semilla, usada por defecto por la app y por las pruebas de lectura. |
| Docker con BackVynils (opcional) | Backend local para casos manuales de escritura sin alterar los datos compartidos. |
| GitHub (issues, tablero y wiki) | Reporte de defectos, seguimiento y evidencia. |

**Recursos económicos para outsourcing.** No se contratan servicios ni herramientas de terceros de pago. Las actividades se hacen dentro del equipo.

**Resumen general de presupuesto**

| Categoría | Detalle | Costo (USD) |
| :--- | :--- | :---: |
| Recursos humanos | Trabajo académico de los 4 integrantes | 0 |
| Recursos computacionales | Equipos y teléfonos propios, emuladores y backend compartido | 0 |
| Outsourcing | No aplica | 0 |
| **Total** | | **0** |

---

## 3. TNT: técnicas, niveles y tipos de pruebas

La estrategia sigue enfocada en pruebas **funcionales a nivel de sistema y de aceptación**, de extremo a extremo, y suma **regresión**, **pruebas de componentes** y **pruebas no funcionales de desempeño**.

| Nivel | Tipo | Técnica | Descripción | Objetivo (ID) |
| :--- | :--- | :--- | :--- | :---: |
| **Sistema** | Funcional, caja negra, positiva | **E2E automatizada con Espresso contra el backend real** | Escenarios de lectura que recorren cada historia completa: pantalla → ViewModel → repositorio → Service Adapter → HTTP → BackVynils con datos semilla conocidos. | [OBJ-01], [OBJ-02] |
| **Sistema** | Funcional, caja negra, negativa y mixta | **E2E automatizada con Espresso contra MockWebServer** | Carga lenta, error del servidor (500), recurso inexistente (404), listas vacías y **todas las escrituras** (`POST`), para no alterar los datos compartidos. Incluyen los flujos de reintento. | [OBJ-01], [OBJ-02] |
| **Sistema** | Funcional, caja negra, mixta | **Pruebas de navegación** | Perfil → listados → detalles → regreso, con los botones de la app, la barra inferior y la tecla atrás del sistema. | [OBJ-01] |
| **Sistema** | Funcional, caja negra | **Regresión automatizada** | La suite completa (escenarios de HU01 a HU08) se ejecuta en cada PR y antes del release para detectar daños colaterales en las funcionalidades existentes. | [OBJ-03] |
| **Componente** | Funcional, caja blanca | **Pruebas unitarias JVM** | ViewModels, repositorios, mapeadores y Service Adapter con una API falsa (`FakeVinilosApi`) y corrutinas de prueba. Complementan los escenarios E2E y corren en segundos. | [OBJ-03] |
| **Sistema** | Funcional, caja negra, positiva y negativa | **E2E manuales guiadas por casos** | Instalación del APK, pérdida real de conexión, rotación, fidelidad con el prototipo y escrituras contra un backend local. | [OBJ-06], [OBJ-07] |
| **Sistema** | Funcional, caja negra, exploratoria | **Sesiones exploratorias manuales** | Una sesión de 60 minutos por historia nueva, con una carta de exploración. | [OBJ-06], [OBJ-07] |
| **Sistema** | Compatibilidad | **Regresión en matriz de API** | La suite completa en API 21, una API intermedia y API 37 antes del release. | [OBJ-04] |
| **Sistema** | No funcional, desempeño | **Perfilamiento en dispositivos físicos** | CPU, memoria, red, fluidez y tiempo de arranque de cada historia con Android Studio Profiler y `adb`, en tres dispositivos diferentes. | [OBJ-05] |
| **Código** | Estático | **Análisis con Android Lint** | Advertencias de desempeño, recursos sin uso y uso de APIs por versión, base para las microoptimizaciones. | [OBJ-05] |
| **Aceptación** | Funcional, caja negra, mixta | **Verificación de criterios con el APK** | Se recorre cada historia con el APK del release y se confirma cada criterio de aceptación. | [OBJ-02], [OBJ-06] |

**Herramienta de automatización: Espresso.** Como en el Sprint 1, el equipo automatiza **solo con Espresso**: está integrado al proyecto, corre con JUnit desde Android Studio o Gradle y no requiere infraestructura adicional. Kraken queda fuera de este sprint.

**Espresso con layouts XML.** La estrategia del Sprint 1 planeó la interfaz en Jetpack Compose. La app se construyó con **XML y Fragments**, así que las pruebas siguen exactamente el modelo del codelab del curso:

| Concepto del codelab | En las pruebas de Vinilos | Ejemplo |
| :--- | :--- | :--- |
| `ActivityScenarioRule<MainActivity>` | `VinilosTestRule`, que lanza `MainActivity` y registra el *idling resource* de red | `@get:Rule val vinilos = VinilosTestRule()` |
| `onView(ViewMatcher)` | `withId`, `withText` y `allOf` | `onView(withId(R.id.tab_artists))` |
| `ViewAction` con `perform()` | `click()`, `replaceText()`, `scrollTo()`, `closeSoftKeyboard()` | `.perform(click())` |
| `ViewAssertion` con `check()` | `matches(isDisplayed())`, `matches(withText(...))`, `matches(hasDescendant(...))` | `.check(matches(isDisplayed()))` |
| `withId(R.id.x)` | Identificadores de los layouts XML ([sección 5.3](#53-elementos-de-interacción)) | `R.id.album_list` |

---

## 4. Distribución de esfuerzo

**Descripción de la estrategia de distribución.** El esfuerzo se reparte entre la **automatización E2E de las historias nuevas**, la **regresión** de las existentes y el **perfilamiento de desempeño**, que es el foco nuevo de esta iteración. Cada autor automatiza su propia historia en el mismo PR y otro integrante la prueba manualmente. La regresión es barata porque ya está automatizada: se ejecuta en cada PR. El perfilamiento se concentra en la semana 6, cuando las historias están integradas, y se reparte según los dispositivos físicos disponibles.

**Proporción del esfuerzo de pruebas por técnica**

| Técnica | Proporción |
| :--- | :---: |
| Automatización E2E con Espresso de las historias nuevas (diseño, implementación y ejecución) | 35 % |
| Regresión automatizada en cada PR y en la matriz de API | 15 % |
| Perfilamiento de desempeño y análisis con Lint | 25 % |
| E2E manuales guiadas, verificación de aceptación y sesiones exploratorias | 15 % |
| Gestión de defectos y reporte de resultados | 10 % |

**Cronograma y actividades**

| Semana | Fase / Actividad | Recurso asignado | Tiempo asignado (proporción del esfuerzo de pruebas del sprint) | Recursos computacionales activos |
| :--- | :--- | :--- | :---: | :--- |
| **Semana 5** (2–8 nov.) | **Preparación y regresión base:** estrategia, escenarios e identificadores de HU05 a HU08, regresión de HU01 a HU04 sobre `develop`, pruebas de HU05. | Responsable de la estrategia, autores de las historias | 25 % | Equipos locales, Android Studio, emulador API 37, backend compartido, MockWebServer |
| **Semana 6** (9–12 nov.) | **Implementación y ejecución:** pruebas de HU06, HU07 y HU08 en cada PR, regresión en cada integración, casos manuales, sesiones exploratorias cruzadas y perfilamiento en dispositivos físicos. | Autores (automatización y perfilamiento), probadores cruzados (manual y exploratoria) | 50 % | Emuladores, teléfonos físicos, Android Studio Profiler, backend compartido y local |
| **Semana 6** (13–15 nov.) | **Regresión final y cierre:** suite completa en API 21, intermedia y 37, verificación de aceptación con el APK, reejecución de defectos, reporte de resultados y de desempeño, release y APK. | Todo el equipo, artefactos de prueba, responsable de TR-14 | 25 % | Matriz de emuladores, teléfonos físicos, backend compartido |

---

## 5. Diseño de las pruebas

### 5.1 Entorno y datos de prueba

| Elemento | Definición |
| :--- | :--- |
| **Backend** | Por defecto, el backend compartido de BackVynils por HTTPS (`BuildConfig.BASE_URL`). Se puede cambiar al compilar con `-PVINILOS_BASE_URL=<url>`, por ejemplo hacia un BackVynils local en Docker. |
| **Datos** | Los datos semilla de BackVynils (`DataSetup`), resumidos abajo. Las pruebas automatizadas **no escriben** en el backend compartido. |
| **Servidor simulado** | MockWebServer dentro de `androidTest`. `VinilosTestRule` recibe la URL del servidor y `TestVinilosApplication` crea un `AppContainer` nuevo por prueba, con cachés independientes. |
| **Escrituras (HU07 y HU08)** | Solo contra MockWebServer, que registra el cuerpo del `POST` y simula la respuesta. Así se verifica lo que envía la app sin crear datos en el backend compartido. |
| **Sincronización** | `NetworkIdlingResource`, registrado por `VinilosTestRule`, hace que Espresso espere las peticiones en curso. `awaitView` espera hasta 5 segundos los cambios asíncronos de las listas. Nunca `Thread.sleep`. |
| **Estado inicial** | Cada prueba arranca en P01, sin perfil guardado. |
| **Animaciones** | Desactivadas en el dispositivo de pruebas, como indica el codelab ([sección 6.3](#63-ejecución)). |

**Datos semilla que usan los escenarios**

| Álbum (id) | Género · sello | Artista | Tracks |
| :--- | :--- | :--- | :--- |
| Buscando América (100) | Salsa · Elektra | Rubén Blades | Decisiones (5:05), Desapariciones (6:29) |
| Poeta del pueblo (101) | Salsa · Elektra | Rubén Blades | Ninguno |
| A Night at the Opera (102) | Rock · EMI | Queen | Ninguno |
| A Day at the Races (103) | Rock · EMI | Queen | Ninguno |

| Artista (id) | Tipo | Fecha |
| :--- | :--- | :--- |
| Rubén Blades Bellido de Luna (100) | Músico | Nacimiento: 16/07/1948 |
| Queen (101) | Banda | Creación |

| Coleccionista (id) | Teléfono · correo | Artista favorito | Álbum de su colección |
| :--- | :--- | :--- | :--- |
| Manolo Bellon (100) | 3502457896 · manollo@caracol.com.co | Rubén Blades | Buscando América |
| Jaime Monsalve (101) | 3012357936 · jmonsalve@rtvc.com.co | Queen | Poeta del pueblo |

### 5.2 Matriz de dispositivos

La app debe ejecutarse desde **Android 5.0 Lollipop (API 21)**, como exige el curso.

| Nivel de API | Dispositivo | Pruebas |
| :--- | :--- | :--- |
| API 21 (Android 5.0) | Emulador de pantalla pequeña | Suite automatizada completa y caso PM-01 |
| API intermedia (API 27 o 30) | Emulador de pantalla estándar | Suite automatizada completa |
| API 37 (`targetSdk`) | Emulador Medium Phone | Suite automatizada completa en cada PR |
| Tres teléfonos físicos diferentes | Los de los integrantes, de fabricante, versión de Android o memoria distintos | Perfilamiento ([sección 7](#7-análisis-de-desempeño)) y casos manuales con el APK |

### 5.3 Elementos de interacción

Como en el paso 3 del codelab, antes de automatizar se definen los elementos con los que interactúan las pruebas. En XML se identifican con `android:id`. Esta tabla es el **contrato entre quien implementa la pantalla y quien la prueba**. Para HU06 y HU08 son los identificadores acordados para su implementación.

| Pantalla | Elementos (`R.id`) |
| :--- | :--- |
| P01 Selección de perfil | `profile_name` · `profile_role` · `continue_button` |
| Barra superior e inferior | `profile_chip` · `bottom_bar` · `tab_albums` · `tab_artists` · `tab_collectors` |
| P02 Catálogo | `album_list` · `search_field` · chips `genre_*` · `loading` · `empty` · `error` con `error_message` y `retry_button` · `create_album_button` (solo coleccionista). En cada tarjeta: `artist` · `meta` |
| P03 Detalle de álbum | `cover` · `album_name` · `release_date` · `genre` · `record_label` · `description` · `performers` · `tracks` · `tracks_empty` · `progress` · `error_message` · `retry_button` · `close_button` · `add_track_button` (solo coleccionista, HU08) |
| P04 Artistas | `artist_list` · `search_field`. En cada tarjeta: `type_badge` |
| P05 / P05b Detalle de artista | `name` · `type_badge` · `date_chip` · `album_list` · `members_section` · `members_empty` · `back_button` |
| P06 Coleccionistas | `collector_list` · `search_field` · `loading` · `empty` · `error` con `retry_button`. En cada tarjeta: `collector_name` · `collector_email` |
| P07 Detalle de coleccionista | Ya existen: `avatar` · `collector_name` · `collector_email` · `progress` · `error` · `back_button`. Se agregan con HU06: `collector_phone` · `favorite_artist_list` · `favorites_empty` · `collection_album_list` · `collection_empty` · `retry_button` |
| P08 Crear álbum | `name_input` · `cover_input` · `release_date_input` · `description_input` · `genre_input` · `record_label_input`, cada uno con su `*_error` · `save_button` · `cancel_button` · `submit_error` · `confirm_button` |
| P09 Agregar track | `track_name_input` · `track_duration_input`, cada uno con su `*_error` · `save_track_button` · `cancel_button` · `submit_error` |

### 5.4 Escenarios E2E automatizados

Tipo: **P** positivo, **N** negativo, **M** mixto (falla y luego se recupera). Datos: **Real** (backend con datos semilla) o **Mock** (MockWebServer). Los IDs del Sprint 1 se conservan y los nuevos continúan la numeración. La última columna indica la clase y el método de `androidTest` que implementan el escenario. Para HU06 y HU08 son los nombres acordados para su implementación.

**Selección de perfil**

| ID | Historia | Escenario | Tipo | Datos | Clase · método |
| :--- | :---: | :--- | :---: | :---: | :--- |
| PE-TR-01 | — | El visitante elige su perfil y llega al catálogo. | P | Real | `ProfileSelectionTest.elVisitanteEntraAlCatalogo` |
| PE-TR-02 | — | El coleccionista escoge su perfil y continúa al catálogo. | P | Real | `ProfileSelectionTest.elColeccionistaEscogeSuPerfilYContinua` |
| PE-TR-03 | — | El chip de perfil permite volver a P01 y cambiar de perfil. | P | Real | `ProfileSelectionTest.elChipDePerfilPermiteCambiarDePerfil` |

**HU01 Catálogo de álbumes (regresión)**

| ID | Historia | Escenario | Tipo | Datos | Clase · método |
| :--- | :---: | :--- | :---: | :---: | :--- |
| PE-HU01-01 | HU01 | El catálogo muestra los 4 álbumes del backend al recorrer la lista. | P | Real | `HU01AlbumCatalogTest.recorreLosCuatroAlbumesDelCatalogo` |
| PE-HU01-02 | HU01 | La tarjeta muestra nombre, artista, año y género. | P | Real | `HU01AlbumCatalogTest.muestraElCatalogoConNombreArtistaAnioYGenero` |
| PE-HU01-03 | HU01 | Mientras la respuesta tarda, se ve el indicador de carga y luego el catálogo. | P | Mock | `AlbumErrorFlowTest.muestraCargaMientrasEsperaLaRespuesta` |
| PE-HU01-04 | HU01 | Ante un error 500 se muestran el mensaje de error y el botón de reintentar. | N | Mock | `AlbumErrorFlowTest.catalogoError500PermiteReintentar` |
| PE-HU01-05 | HU01 | Tras el error, reintentar vuelve a pedir los datos y muestra el catálogo. | M | Mock | `AlbumErrorFlowTest.catalogoError500PermiteReintentar` |
| PE-HU01-06 | HU01 | Con una lista vacía se muestra el estado vacío. | N | Mock | `AlbumErrorFlowTest.catalogoVacioMuestraEstadoVacio` |
| PE-HU01-07 | HU01 | Tocar un álbum abre su detalle. | P | Real | `HU02AlbumDetailTest.muestraInformacionCompletaYTracks` |
| PE-HU01-08 | HU01 | El filtro por género deja solo los álbumes de ese género. | P | Real | `HU01AlbumCatalogTest.filtraPorGenero` |
| PE-HU01-09 | HU01 | La búsqueda por artista encuentra los álbumes sin importar tildes ni mayúsculas. | P | Real | `HU01AlbumCatalogTest.buscaPorArtistaSinTildes` |
| PE-HU01-10 | HU01 | Una búsqueda sin coincidencias muestra el mensaje que lo indica. | N | Real | `HU01AlbumCatalogTest.informaCuandoNingunAlbumCoincide` |
| PE-HU01-11 | HU01 | La barra inferior muestra las pestañas de álbumes, artistas y coleccionistas. | P | Real | `HU01AlbumCatalogTest.muestraLaBarraDeNavegacionConLasTresPestanas` |

**HU02 Detalle de álbum (regresión)**

| ID | Historia | Escenario | Tipo | Datos | Clase · método |
| :--- | :---: | :--- | :---: | :---: | :--- |
| PE-HU02-01 | HU02 | El detalle de *Buscando América* muestra portada, nombre, fecha, género, sello y descripción. | P | Real | `HU02AlbumDetailTest.muestraInformacionCompletaYTracks` |
| PE-HU02-02 | HU02 | El detalle lista los artistas del álbum (Rubén Blades). | P | Real | `HU02AlbumDetailTest.muestraInformacionCompletaYTracks` |
| PE-HU02-03 | HU02 | El detalle lista los tracks con nombre y duración (*Decisiones* 5:05 y *Desapariciones* 6:29). | P | Real | `HU02AlbumDetailTest.muestraInformacionCompletaYTracks` |
| PE-HU02-04 | HU02 | Un álbum sin tracks (*Poeta del pueblo*) muestra el mensaje que lo indica. | N | Real | `HU02AlbumDetailTest.albumSinTracksMuestraMensaje` |
| PE-HU02-05 | HU02 | Cerrar el detalle regresa al catálogo. | P | Real | `HU02AlbumDetailTest.cerrarRegresaAlCatalogo` |
| PE-HU02-06 | HU02 | Ante un error al cargar el detalle se puede reintentar y se muestra el álbum. | M | Mock | `AlbumErrorFlowTest.detalleErrorPermiteReintentar` |
| PE-HU02-07 | HU02 | Un álbum inexistente (404) muestra un mensaje de error sin cerrar la aplicación. | N | Mock | `AlbumErrorFlowTest.detalle404MuestraMensajeSinCerrarLaApp` |
| PE-HU02-08 | HU02 | Recrear la Activity (por ejemplo, al rotar) conserva el detalle. | P | Real | `HU02AlbumDetailTest.recrearActivityConservaElDetalle` |
| PE-HU02-09 | HU02 | Abrir un artista desde el álbum y volver conserva el álbum. | P | Real | `HU02AlbumDetailTest.abrirArtistaYVolverConservaElAlbum` |
| PE-HU02-10 | HU02, HU04 | Abrir un álbum desde el detalle de un artista y volver. | P | Real | `HU02AlbumDetailTest.abrirAlbumDesdeArtistaYVolver` |

**HU03 Listado de artistas (regresión)**

| ID | Historia | Escenario | Tipo | Datos | Clase · método |
| :--- | :---: | :--- | :---: | :---: | :--- |
| PE-HU03-01 | HU03 | El listado combina músicos y bandas con nombre e indicador de tipo. | P | Real | `HU03ArtistListTest.muestraElListadoDeArtistasConMusicosYBandas` |
| PE-HU03-02 | HU03 | El filtro por tipo deja solo músicos o solo bandas. | P | Real | `HU03ArtistListTest.filtraPorTipoMusicosYBandas` |
| PE-HU03-03 | HU03 | La búsqueda por nombre encuentra al artista sin importar tildes. | P | Real | `HU03ArtistListTest.buscaPorNombreDeArtistaSinTildes` |
| PE-HU03-04 | HU03 | Una búsqueda sin coincidencias muestra el mensaje que lo indica. | N | Real | `HU03ArtistListTest.informaCuandoNingunArtistaCoincide` |
| PE-HU03-05 | HU03 | La barra inferior alterna entre el catálogo de álbumes y el de artistas. | P | Real | `HU03ArtistListTest.navegaEntreCatalogoDeAlbumesYArtistas` |

**HU04 Detalle de artista (regresión)**

| ID | Historia | Escenario | Tipo | Datos | Clase · método |
| :--- | :---: | :--- | :---: | :---: | :--- |
| PE-HU04-01 | HU04 | El detalle del músico (Rubén Blades) muestra nombre, tipo, fecha de nacimiento y sus álbumes, sin sección de integrantes. | P | Real | `HU04ArtistDetailTest.muestraElDetalleDelMusicoConSusAlbumes` |
| PE-HU04-02 | HU04 | El detalle de la banda (Queen) muestra fecha de creación, sus álbumes y la sección de integrantes. | P | Real | `HU04ArtistDetailTest.muestraElDetalleDeLaBandaConSusAlbumesEIntegrantes` |
| PE-HU04-03 | HU04 | El botón volver regresa al listado de artistas. | P | Real | `HU04ArtistDetailTest.elBotonVolverRegresaAlListadoDeArtistas` |
| PE-HU04-04 | HU04 | La tecla atrás del sistema regresa al listado de artistas. | P | Real | `HU04ArtistDetailTest.laTeclaAtrasDelSistemaRegresaAlListadoDeArtistas` |

**HU05 Listado de coleccionistas** (detalle en [Pruebas de HU05](Pruebas-HU05))

| ID | Historia | Escenario | Tipo | Datos | Clase · método |
| :--- | :---: | :--- | :---: | :---: | :--- |
| PE-HU05-01 | HU05 | El listado muestra los nombres y correos de la respuesta. | P | Mock | `HU05CollectorListTest.muestraNombresYCorreosDelListado` |
| PE-HU05-02 | HU05 | La búsqueda no distingue tildes ni mayúsculas, y al limpiarla vuelve el listado completo. | P | Mock | `HU05CollectorListTest.buscaSinTildesYRecuperaElListadoAlLimpiar` |
| PE-HU05-03 | HU05 | Una búsqueda sin coincidencias lo informa y permite otra consulta. | N | Mock | `HU05CollectorListTest.informaBusquedaSinResultadosYPermiteOtraConsulta` |
| PE-HU05-04 | HU05 | Tocar un coleccionista abre el correcto y al volver conserva la búsqueda. | P | Mock | `HU05CollectorListTest.abreElColeccionistaSeleccionadoYConservaBusquedaAlVolver` |
| PE-HU05-05 | HU05 | Recrear la pantalla conserva la búsqueda. | P | Mock | `HU05CollectorListTest.conservaLaBusquedaAlRecrearLaPantalla` |
| PE-HU05-06 | HU05 | Una respuesta sin coleccionistas muestra el estado vacío. | N | Mock | `HU05CollectorListTest.muestraEstadoVacioCuandoNoHayColeccionistas` |
| PE-HU05-07 | HU05 | Tras un error 500, reintentar muestra el listado. | M | Mock | `HU05CollectorListTest.permiteReintentarDespuesDeUnErrorDelServidor` |
| PE-HU05-08 | HU05 | Mientras la respuesta está pendiente se muestra la carga. | P | Mock | `HU05CollectorListTest.muestraCargaMientrasEsperaLaRespuesta` |

**HU06 Detalle de coleccionista**

| ID | Historia | Escenario | Tipo | Datos | Clase · método |
| :--- | :---: | :--- | :---: | :---: | :--- |
| PE-HU06-01 | HU06 | El detalle de Manolo Bellon muestra nombre, teléfono (3502457896) y correo (manollo@caracol.com.co). | P | Real | `HU06CollectorDetailTest.muestraNombreTelefonoYCorreo` |
| PE-HU06-02 | HU06 | El detalle lista sus artistas favoritos (Rubén Blades). | P | Real | `HU06CollectorDetailTest.listaLosArtistasFavoritos` |
| PE-HU06-03 | HU06 | El detalle lista los álbumes de su colección (*Buscando América*). | P | Real | `HU06CollectorDetailTest.listaLosAlbumesDeLaColeccion` |
| PE-HU06-04 | HU06 | Un coleccionista sin favoritos ni álbumes muestra los mensajes que lo indican. | N | Mock | `HU06CollectorDetailTest.muestraMensajesCuandoNoHayFavoritosNiAlbumes` |
| PE-HU06-05 | HU06 | Tras un error 500 al cargar el detalle, reintentar lo muestra. | M | Mock | `HU06CollectorDetailTest.permiteReintentarDespuesDeUnError` |
| PE-HU06-06 | HU06 | Un coleccionista inexistente (404) muestra un mensaje sin cerrar la aplicación. | N | Mock | `HU06CollectorDetailTest.coleccionistaInexistenteMuestraMensaje` |
| PE-HU06-07 | HU06 | Volver desde el detalle regresa al listado de coleccionistas. | P | Real | `HU06CollectorDetailTest.volverRegresaAlListado` |

**HU07 Crear álbum** (las escrituras usan MockWebServer)

| ID | Historia | Escenario | Tipo | Datos | Clase · método |
| :--- | :---: | :--- | :---: | :---: | :--- |
| PE-HU07-01 | HU07 | La opción de crear álbum solo aparece en modo coleccionista. | P | Mock | `HU07CreateAlbumTest.opcionCrearAlbumSoloEstaDisponibleEnModoColeccionista` |
| PE-HU07-02 | HU07 | Guardar con los campos vacíos muestra el error junto a cada campo. | N | Mock | `HU07CreateAlbumTest.muestraErroresDeValidacionCuandoLosCamposEstanVacios` |
| PE-HU07-03 | HU07 | Una URL de portada inválida muestra su error, que desaparece al corregirla. | M | Mock | `HU07CreateAlbumTest.validaFormatoDeUrlDePortadaYLimpiaErrorAlCorregirla` |
| PE-HU07-04 | HU07 | Guardar con éxito envía el `POST`, confirma y el álbum aparece en el catálogo. | P | Mock | `HU07CreateAlbumTest.creaUnAlbumExitosamenteConfirmaYApareceEnElCatalogo` |
| PE-HU07-05 | HU07 | Un error del servidor al guardar se muestra y permite reintentar. | M | Mock | `HU07CreateAlbumTest.muestraErrorDelServidorAlGuardarYPermiteReintentar` |
| PE-HU07-06 | HU07 | Cancelar regresa al catálogo sin crear el álbum. | P | Mock | `HU07CreateAlbumTest.cancelarRegresaAlCatalogoSinCrearElAlbum` |

**HU08 Asociar tracks a un álbum** (las escrituras usan MockWebServer)

| ID | Historia | Escenario | Tipo | Datos | Clase · método |
| :--- | :---: | :--- | :---: | :---: | :--- |
| PE-HU08-01 | HU08 | La opción de agregar track aparece en el detalle del álbum solo en modo coleccionista. | P | Mock | `HU08AddTrackTest.opcionAgregarTrackSoloEstaDisponibleEnModoColeccionista` |
| PE-HU08-02 | HU08 | Guardar con los campos vacíos muestra el error junto a cada campo. | N | Mock | `HU08AddTrackTest.muestraErroresCuandoLosCamposEstanVacios` |
| PE-HU08-03 | HU08 | Una duración fuera del formato `mm:ss` (por ejemplo `5:5`, `abc` o `03:75`) muestra su error. | N | Mock | `HU08AddTrackTest.validaElFormatoMmSsDeLaDuracion` |
| PE-HU08-04 | HU08 | Guardar con éxito envía el `POST` con nombre y duración, y el track aparece en el detalle del álbum. | P | Mock | `HU08AddTrackTest.agregaUnTrackYApareceEnElDetalle` |
| PE-HU08-05 | HU08 | Un error del servidor al guardar se muestra y permite reintentar. | M | Mock | `HU08AddTrackTest.muestraErrorDelServidorYPermiteReintentar` |
| PE-HU08-06 | HU08 | Cancelar regresa al detalle sin crear el track. | P | Mock | `HU08AddTrackTest.cancelarRegresaAlDetalleSinCrearElTrack` |

**Distribución:** 60 escenarios: 40 positivos (67 %), 13 negativos (22 %) y 7 mixtos (12 %), cercana a la proporción 60/30/10 de [OBJ-01]. Cada historia tiene sus propios escenarios: HU01 11, HU02 10, HU03 5, HU04 4, HU05 8, HU06 7, HU07 6, HU08 6, más 3 de selección de perfil.

### 5.5 Casos E2E manuales

Se ejecutan con el APK, en emulador o en un dispositivo físico, y su resultado se registra en el reporte de resultados. Los casos de escritura (PM-09 y PM-10) se ejecutan contra un BackVynils local para no alterar los datos compartidos.

| ID | Historia | Caso | Resultado esperado | Tipo |
| :--- | :---: | :--- | :--- | :---: |
| PM-01 | — | Instalar el APK del release en un dispositivo limpio con API 21 y en un teléfono físico, y abrir la app. | La app se instala y abre en la selección de perfil, sin errores. | P |
| PM-02 | HU01 | Recorrer el catálogo completo y compararlo con el prototipo (P02). | Se ven los álbumes con portada, nombre, artista y año, según el diseño. | P |
| PM-03 | HU01, HU05 | Abrir el catálogo y el listado de coleccionistas en modo avión, luego activar la red y reintentar. | Se ve el mensaje de error; al reintentar con red aparece el contenido. | M |
| PM-04 | HU02 | Abrir el detalle de *Buscando América* y de *Poeta del pueblo* y compararlos con el prototipo (P03). | El primero muestra sus 2 tracks; el segundo, el mensaje de "sin tracks". | P |
| PM-05 | HU01 a HU08 | Rotar la pantalla en cada listado, detalle y formulario, con datos escritos en los formularios. | La pantalla conserva su contenido y los datos escritos, sin cerrarse ni mostrar errores. | P |
| PM-06 | HU01 a HU06 | Navegar listado → detalle → artista o álbum relacionado y volver con la tecla atrás hasta salir. | Cada paso regresa a la pantalla anterior y la app sale sin cierre inesperado. | P |
| PM-07 | HU03, HU04 | Recorrer artistas, un músico y una banda, y compararlos con el prototipo (P04, P05 y P05b). | Imagen, nombre, tipo, fecha, álbumes e integrantes según el diseño. | P |
| PM-08 | HU05, HU06 | Recorrer coleccionistas y el detalle de Manolo Bellon y de Jaime Monsalve, y compararlos con el prototipo (P06 y P07). | Nombre, teléfono, correo, artistas favoritos y álbumes según los datos semilla. | P |
| PM-09 | HU07 | Como coleccionista, crear un álbum con el backend local, con campos inválidos primero y válidos después. | Se ven los errores junto a cada campo; al corregirlos se confirma y el álbum aparece en el catálogo. | M |
| PM-10 | HU08 | Como coleccionista, agregar un track con duración inválida y luego válida al álbum creado en PM-09. | Se ve el error de formato; al corregirlo el track aparece en el detalle. | M |
| PM-11 | HU07, HU08 | Entrar como visitante y revisar el catálogo y el detalle de un álbum. | No aparecen las opciones de crear álbum ni de agregar track. | N |

**Cartas de las sesiones exploratorias (60 minutos cada una)**
- **HU05:** búsquedas con tildes, mayúsculas y espacios; borrar y escribir rápido; rotar durante la carga; abrir y cerrar varios coleccionistas seguidos.
- **HU06:** coleccionistas con y sin favoritos o álbumes; textos largos; pérdida de conexión al abrir el detalle; navegación de ida y vuelta desde el listado.
- **HU07:** valores límite en cada campo (textos muy largos, emojis, URL sin `https`, fechas futuras); doble toque en guardar; rotación con el formulario lleno; cancelar a mitad del formulario.
- **HU08:** duraciones límite (`00:00`, `59:59`, `60:00`, `9:99`); nombres largos; doble toque en guardar; volver al detalle y comprobar que el track no se duplique.

### 5.6 Trazabilidad con los criterios de aceptación

| Historia | Criterio de aceptación | Escenarios automatizados | Casos manuales |
| :---: | :--- | :--- | :--- |
| HU01 | La lista muestra portada, nombre, artista y año. | PE-HU01-01, PE-HU01-02, PE-HU01-06 | PM-02 |
| HU01 | Hay indicador de carga y, si falla, un mensaje con opción de reintentar. | PE-HU01-03, PE-HU01-04, PE-HU01-05 | PM-03 |
| HU01 | Al tocar un álbum se navega a su detalle. | PE-HU01-07 | PM-06 |
| HU02 | Se muestran portada, nombre, fecha, género, sello y descripción. | PE-HU02-01 | PM-04 |
| HU02 | Se listan los artistas y los tracks (nombre y duración). | PE-HU02-02, PE-HU02-03 | PM-04 |
| HU02 | Si el álbum no tiene tracks, se muestra un mensaje. | PE-HU02-04 | PM-04 |
| HU03 | La lista incluye músicos y bandas, con imagen y nombre, y distingue el tipo. | PE-HU03-01, PE-HU03-02 | PM-07 |
| HU03 | Al tocar un artista se navega a su detalle. | PE-HU04-01, PE-HU04-02 | PM-07 |
| HU04 | Se muestran imagen, nombre, descripción y fecha de nacimiento o de creación. | PE-HU04-01, PE-HU04-02 | PM-07 |
| HU04 | Se listan los álbumes del artista; al tocar uno se navega a su detalle. | PE-HU04-01, PE-HU02-10 | PM-06 |
| HU04 | Para bandas, se listan sus músicos. | PE-HU04-02 | PM-07 |
| HU05 | Se muestra la lista de coleccionistas con su nombre. | PE-HU05-01, PE-HU05-06 | PM-08 |
| HU05 | Al tocar un coleccionista se navega a su detalle. | PE-HU05-04 | PM-08 |
| HU06 | Se muestran nombre, teléfono y correo. | PE-HU06-01 | PM-08 |
| HU06 | Se listan sus artistas favoritos y los álbumes de su colección. | PE-HU06-02, PE-HU06-03, PE-HU06-04 | PM-08 |
| HU07 | El formulario pide los seis campos y todos son obligatorios. | PE-HU07-02 | PM-09 |
| HU07 | Género y sello se eligen de una lista cerrada. | PE-HU07-04 | PM-09 |
| HU07 | Los errores se muestran junto al campo; al guardar se confirma y el álbum aparece en el catálogo. | PE-HU07-02, PE-HU07-03, PE-HU07-04 | PM-09 |
| HU07 | La opción solo está disponible en modo coleccionista. | PE-HU07-01 | PM-11 |
| HU08 | Desde el detalle se abre un formulario con nombre y duración `mm:ss`, ambos obligatorios. | PE-HU08-02, PE-HU08-03 | PM-10 |
| HU08 | Al guardar con éxito, el track aparece en el detalle del álbum. | PE-HU08-04 | PM-10 |
| HU08 | La opción solo está disponible en modo coleccionista. | PE-HU08-01 | PM-11 |

### 5.7 Criterios de entrada y salida

| Momento | Criterios |
| :--- | :--- |
| **Entrada** | La historia está implementada en su rama `feature/HUxx-...` desde `develop` actualizado, el proyecto compila en local, el backend responde con los datos semilla y los identificadores de la [sección 5.3](#53-elementos-de-interacción) están en los layouts. |
| **Integración de un PR a `develop`** | Pasan los escenarios de la historia **y la suite completa** (regresión), para el autor y para el revisor. Las pruebas unitarias pasan y Lint no reporta errores. El PR indica qué escenarios cubre, referencia su issue, tiene la aprobación de un compañero y se integra con *Squash and merge*. |
| **Salida (release)** | El 100 % de los escenarios automatizados pasa en la matriz de API o tiene su defecto registrado, los casos manuales están ejecutados, cada historia está perfilada en tres dispositivos físicos, no hay defectos críticos ni altos abiertos, el reporte de resultados y el de desempeño están en la wiki y el APK está en el release. |

---

## 6. Implementación con Espresso

### 6.1 Convenciones

| Elemento | Convención |
| :--- | :--- |
| Ubicación | `app/src/androidTest/java/co/edu/uniandes/vinilos/` |
| Una clase por historia | `HUxx<Nombre>Test`: `HU01AlbumCatalogTest` … `HU08AddTrackTest`, más `ProfileSelectionTest` y `AlbumErrorFlowTest` |
| Nombre del método | En español, describe el escenario, por ejemplo `muestraElDetalleDelMusicoConSusAlbumes()`. El ID del escenario se relaciona en la [sección 5.4](#54-escenarios-e2e-automatizados). |
| Anotaciones | `@RunWith(AndroidJUnit4::class)` en la clase, `VinilosTestRule` con `@get:Rule` y `@Before` para llegar a la pantalla bajo prueba |
| Servidor simulado | `RuleChain.outerRule(servidor).around(VinilosTestRule { url })`, con un `Dispatcher` de MockWebServer por ruta y método |
| Selectores | `withId` con los identificadores de la [sección 5.3](#53-elementos-de-interacción); `withText` para validar los datos |
| Esperas | `NetworkIdlingResource` y `awaitView`; nunca `Thread.sleep` |
| Ejecutor | `VinilosTestRunner`, que usa `TestVinilosApplication` para reemplazar la URL del backend y aislar las cachés |

### 6.2 Ejemplo de escenario

Escenario PE-HU04-01, tomado de las pruebas del repositorio:

```kotlin
@RunWith(AndroidJUnit4::class)
class HU04ArtistDetailTest {

    @get:Rule
    val vinilos = VinilosTestRule()

    @Before
    fun enterAsVisitorAndNavigateToArtists() {
        onView(withText(R.string.welcome_visitor_title)).perform(click())
        onView(withId(R.id.tab_artists)).perform(click())
    }

    @Test
    fun muestraElDetalleDelMusicoConSusAlbumes() {
        onView(withText(RUBEN_BLADES)).perform(click())

        onView(allOf(withId(R.id.name), withText(RUBEN_BLADES))).check(matches(isDisplayed()))
        onView(withId(R.id.date_chip)).check(matches(withText("Nacimiento: 16/07/1948")))
        onView(withId(R.id.album_list)).check(matches(hasDescendant(withText("Buscando América"))))
        // Los músicos no tienen sección de integrantes
        onView(withId(R.id.members_section)).check(matches(withEffectiveVisibility(Visibility.GONE)))
    }
}
```

Para un escenario de escritura con MockWebServer (patrón de HU07, que sigue HU08), la prueba verifica también lo que envió la app:

```kotlin
private val app = VinilosTestRule { "http://localhost:${server.port}/" }

@get:Rule
val rules: RuleChain = RuleChain.outerRule(lifecycle).around(app)

@Test
fun agregaUnTrackYApareceEnElDetalle() {
    enterAsCollectorAndOpenAlbum()
    onView(withId(R.id.add_track_button)).perform(click())
    onView(withId(R.id.track_name_input)).perform(replaceText("Decisiones"), closeSoftKeyboard())
    onView(withId(R.id.track_duration_input)).perform(replaceText("05:05"), closeSoftKeyboard())
    onView(withId(R.id.save_track_button)).perform(click())

    assertTrue(lastPostBody.contains("\"duration\""))
    awaitView(withText("Decisiones"))
}
```

### 6.3 Ejecución

1. Desactivar las animaciones del emulador o dispositivo, como indica el codelab:
   ```bash
   adb shell settings put global window_animation_scale 0.0
   adb shell settings put global transition_animation_scale 0.0
   adb shell settings put global animator_duration_scale 0.0
   ```
2. Ejecutar las pruebas:
   - **Desde Android Studio:** clic derecho sobre la clase de pruebas, opción *Run*.
   - **Regresión completa desde consola:** `.\gradlew.bat testDebugUnitTest lintDebug connectedDebugAndroidTest`.
   - **Una sola historia:** `.\gradlew.bat connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.class=co.edu.uniandes.vinilos.HU06CollectorDetailTest"`.
   - **Contra un backend local:** agregar `-PVINILOS_BASE_URL=http://10.0.2.2:3000/`.
3. Revisar los resultados en el panel de Android Studio o en el reporte que genera Gradle en `app/build/reports/androidTests/connected/`.

---

## 7. Análisis de desempeño

### 7.1 Objetivo

Conocer el consumo de recursos de cada historia en dispositivos reales, detectar riesgos de *Application Not Responding* (ANR), fugas o consumo excesivo de memoria, y dar evidencia de las microoptimizaciones del sprint, medidas antes y después de aplicarlas.

### 7.2 Dispositivos

Se perfila en **al menos tres teléfonos físicos diferentes** de los integrantes. Para que la muestra represente la fragmentación, los dispositivos deben diferir en al menos uno de estos aspectos: fabricante, versión de Android o memoria RAM, idealmente con uno de gama baja. El reporte registra de cada dispositivo el modelo, la versión de Android, la RAM y el integrante que lo midió.

### 7.3 Escenarios de perfilamiento

| Historia | Escenario que se perfila |
| :---: | :--- |
| — | Arranque en frío de la app hasta la selección de perfil. |
| HU01 | Abrir el catálogo y desplazarse por toda la lista con sus portadas; buscar y filtrar. |
| HU02 | Abrir y cerrar el detalle de varios álbumes seguidos; rotar en el detalle. |
| HU03 | Abrir el listado de artistas, filtrar por tipo y buscar. |
| HU04 | Abrir el detalle de un músico y de una banda con su imagen; volver. |
| HU05 | Abrir el listado de coleccionistas y buscar. |
| HU06 | Abrir el detalle de un coleccionista con sus favoritos y álbumes; volver. |
| HU07 | Abrir el formulario, completarlo y guardar un álbum (backend local). |
| HU08 | Abrir el formulario de track, completarlo y guardar (backend local). |

### 7.4 Métricas y herramientas

| Métrica | Herramienta | Qué se registra |
| :--- | :--- | :--- |
| **CPU** | Android Studio Profiler, vista de CPU | Porcentaje de uso máximo y promedio durante el escenario, y trabajo pesado en el hilo principal (`main`). |
| **Memoria** | Memory Profiler y `adb shell dumpsys meminfo co.edu.uniandes.vinilos` | Memoria total (PSS), heap de Java/Kotlin y de imágenes, antes y después del escenario. |
| **Fugas de memoria** | *Heap dump* del Memory Profiler | Fragments, ViewModels o bindings que siguen en memoria después de abrir y cerrar una pantalla 10 veces. |
| **Red** | Network Inspector | Número de peticiones por escenario, tamaño de las respuestas y peticiones repetidas que la caché debería evitar. |
| **Fluidez** | `adb shell dumpsys gfxinfo co.edu.uniandes.vinilos` | Fotogramas totales y porcentaje de fotogramas lentos (*janky frames*) al desplazar las listas. |
| **Tiempo de arranque** | `adb shell am start -W co.edu.uniandes.vinilos/.MainActivity` | `TotalTime` del arranque en frío. |
| **ANR** | CPU Profiler y uso del dispositivo | Ninguna operación de red o de disco en el hilo principal y ningún diálogo de "la aplicación no responde". |
| **Microoptimizaciones** | Android Lint (`lintDebug`) | Advertencias de desempeño, recursos sin uso y otros hallazgos antes y después de las correcciones. |

### 7.5 Procedimiento

1. Instalar en cada dispositivo el **mismo APK candidato** al release.
2. Cerrar las otras aplicaciones, tener la batería por encima del 50 % y usar la misma red Wi-Fi.
3. Ejecutar cada escenario **tres veces** y registrar el promedio. Para el arranque en frío, forzar el cierre de la app (`adb shell am force-stop co.edu.uniandes.vinilos`) antes de cada medición.
4. Guardar capturas del Profiler como evidencia.
5. Comparar contra los criterios de aceptación de la [sección 7.6](#76-criterios-de-aceptación-del-desempeño). Si una medición no los cumple, se reporta como issue `bug` y se repite la medición después de la corrección.

### 7.6 Criterios de aceptación del desempeño

| Criterio | Umbral |
| :--- | :--- |
| ANR y cierres inesperados | Ninguno en ningún dispositivo. |
| Hilo principal | Sin peticiones de red ni lecturas de disco; las consultas corren en corrutinas fuera del hilo principal. |
| Memoria | Sin crecimiento sostenido al abrir y cerrar la misma pantalla 10 veces; sin objetos retenidos en el *heap dump*. |
| Red | Volver a un listado ya cargado no repite la petición mientras la caché esté vigente. |
| Arranque en frío | Menor a 5 segundos, el umbral de arranque excesivo de Android vitals. |
| Fluidez | Menos del 50 % de fotogramas lentos al desplazar las listas, el umbral de *rendering* lento de Android vitals. |

### 7.7 Reporte

El reporte de desempeño se publica en la wiki y se enlaza desde los [artefactos de prueba del Sprint 2](Sprint-2#artefactos-de-prueba). Incluye la tabla de dispositivos, las mediciones por historia y dispositivo, las capturas del Profiler, las microoptimizaciones aplicadas con su efecto y los issues que se abrieron.

---

## 8. Gestión de defectos y reporte de resultados

### 8.1 Reporte de defectos

Los defectos funcionales y de desempeño se reportan como **issues** del repositorio con el label `bug`, el label de su historia (`HU01` a `HU08`) y el milestone del sprint. Se consultan con el filtro de [issues con label `bug`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=label%3Abug).

**Formato del reporte**
- **Título:** `[BUG][HU06] Descripción corta del fallo`.
- **Pasos para reproducir**, numerados.
- **Resultado esperado** y **resultado obtenido**.
- **Entorno:** dispositivo o emulador, versión de Android y rama o versión de la app.
- **Evidencia:** captura de pantalla, video o captura del Profiler.
- **Origen:** ID del escenario o caso que lo detectó (por ejemplo, PE-HU06-05 o PM-09), "exploratoria", "regresión" o "perfilamiento".
- **Severidad:**

| Severidad | Descripción | Ejemplo |
| :--- | :--- | :--- |
| **Crítica** | La app se cierra, genera un ANR o impide usar una historia completa. | Cierre inesperado al guardar un álbum. |
| **Alta** | Una funcionalidad falla, muestra datos incorrectos o rompe una historia anterior. | El detalle de un coleccionista muestra los álbumes de otro. |
| **Media** | Falla parcial con una alternativa razonable, o consumo de recursos fuera del umbral. | La memoria crece cada vez que se abre el detalle de un artista. |
| **Baja** | Defecto visual o de texto sin impacto en la función. | Margen u ortografía incorrectos. |

Cuando se corrige un defecto, el PR lo cierra con `Closes #<n>` y el escenario afectado se vuelve a ejecutar con la suite completa.

### 8.2 Reporte de resultados

Los resultados de cada ejecución se publican en la wiki y se enlazan en los [artefactos de prueba del Sprint 2](Sprint-2#artefactos-de-prueba). El primero es el de [resultados del 8 de noviembre de 2026](Resultados-de-Pruebas-2026-11-08), con HU05 y la regresión de las historias anteriores. Cada reporte incluye:
- **Inventario de pruebas:** cada escenario y caso con su resultado por nivel de API (✅ pasa, ❌ falla con el enlace a su issue).
- **Resumen:** escenarios ejecutados, porcentaje de éxito por dispositivo y defectos por severidad y por estado.
- **Evidencia de ejecución:** reporte JUnit o HTML de Gradle y capturas.
- **Desempeño:** el reporte de la [sección 7.7](#77-reporte).

---

## 9. Riesgos y supuestos

| Riesgo o supuesto | Mitigación |
| :--- | :--- |
| El curso exige que la app funcione desde Android 5.0 Lollipop (API 21), y en la entrega del Sprint 1 el `minSdk` era 24. | Bajar el `minSdk` a 21, agregar API 21 a la matriz ([sección 5.2](#52-matriz-de-dispositivos)) y ejecutar PM-01 en ese nivel antes del release. |
| No hay tres dispositivos físicos diferentes disponibles en el equipo. | Confirmar en la reunión de la semana 6 quién tiene teléfono Android y con qué versión. Si faltan, conseguir prestado un dispositivo de gama baja. |
| Las pruebas de escritura podrían dejar datos de prueba en el backend compartido y romper los escenarios de lectura. | Las escrituras automatizadas usan solo MockWebServer; las manuales, un backend local. |
| Los datos del backend compartido cambian y rompen escenarios que dependen de ellos (por ejemplo, PE-HU04-02 con los integrantes de Queen). | Validar los datos semilla antes de la regresión final y, si cambian, registrar el defecto o ajustar el escenario al dato real. |
| HU05 ya incluye una vista de detalle básica del coleccionista (nombre y correo, tomados de la caché del listado), que HU06 debe completar con `GET /collectors/{id}` y `GET /collectors/{id}/albums`. | El autor de HU06 parte de esa implementación y conserva el escenario PE-HU05-04, que verifica la navegación al coleccionista correcto. |
| Las portadas e imágenes son URLs externas que pueden fallar o tardar. | Las pruebas validan los datos y el espacio de la imagen, no que la imagen haya cargado. Glide muestra una imagen de respaldo mientras carga o si falla. |
| Pruebas intermitentes (*flaky*) por la red, las animaciones o el emulador. | Animaciones desactivadas, `NetworkIdlingResource` y `awaitView`, y repetición local antes de reportar un defecto. |
| Con `targetSdk` 37, Android 17 pide un permiso para acceder a la red local, como un backend en `10.0.2.2`. | Usar por defecto el backend compartido por HTTPS; el backend local solo para casos manuales y en versiones donde no aplica la restricción, o conceder el permiso. |
| Las mediciones de desempeño varían entre ejecuciones. | Tres repeticiones por escenario, mismas condiciones del dispositivo y mismo APK. |

---

## 10. Artefactos de prueba

| Artefacto | Dónde está |
| :--- | :--- |
| Estrategia de pruebas | Esta página |
| Estrategia del Sprint 1 | [Estrategia de pruebas del Sprint 1](Estrategia-de-Pruebas-Sprint-1) |
| Inventario y pruebas de HU05 | [Pruebas de HU05](Pruebas-HU05) |
| Reportes de resultados | [Artefactos de prueba del Sprint 2](Sprint-2#artefactos-de-prueba) |
| Scripts y casos en Espresso | `app/src/androidTest/java/co/edu/uniandes/vinilos/` en el repositorio |
| Pruebas unitarias | `app/src/test/java/co/edu/uniandes/vinilos/` en el repositorio |
| Reporte de desempeño | [Artefactos de prueba del Sprint 2](Sprint-2#artefactos-de-prueba) |
| Reportes de defectos | [Issues con label `bug`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=label%3Abug) |
