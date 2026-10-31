# 🧪 Estrategia de pruebas — Sprint 1

Estrategia de pruebas continuas de la iteración 1 de **Vinilos móvil** (HU01 y HU02). Como pide la iteración, se enfoca en **pruebas E2E manuales** y **pruebas E2E basadas en APIs de automatización**, implementadas con **Espresso**. Forma parte de la sección [Sprint 1](Sprint-1#estrategia-de-pruebas).

| | |
| :--- | :--- |
| **Sprint** | Sprint 1 · lunes 19 de octubre al domingo 1 de noviembre de 2026 (semanas 3 y 4) |
| **Historias bajo prueba** | HU01 Consultar catálogo de álbumes · HU02 Consultar detalle de un álbum |
| **Herramientas** | Espresso y APIs de pruebas de Jetpack Compose (AndroidX Test, JUnit 4), MockWebServer |
| **Responsable de la estrategia** | Diego Buitrago (ver [acta de la semana 3](Acta-Semana-3)) |
| **Relacionado** | [Backlog](Backlog-de-Producto) · [Diseño por historia](Diseno-por-Historia) · [Prototipo UX/UI](Prototipo-UX-UI) · [Arquitectura del Sprint 1](Sprint-1#arquitectura) · [Defectos reportados](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=label%3Abug) |

**Contenido:** [1. Aplicación bajo pruebas](#1-aplicación-bajo-pruebas) · [2. Contexto](#2-contexto-de-la-estrategia-de-pruebas) · [3. TNT](#3-tnt-técnicas-niveles-y-tipos-de-pruebas) · [4. Distribución de esfuerzo](#4-distribución-de-esfuerzo) · [5. Diseño de las pruebas](#5-diseño-de-las-pruebas) · [6. Implementación con Espresso](#6-implementación-con-espresso) · [7. Defectos y resultados](#7-gestión-de-defectos-y-reporte-de-resultados) · [8. Riesgos](#8-riesgos-y-supuestos) · [9. Artefactos](#9-artefactos-de-prueba)

---

## 1. Aplicación bajo pruebas

### 1.1 Nombre

Vinilos móvil (`com.example.vinilosapp`), aplicación Android nativa en Kotlin del grupo 12 (MISW4203).

### 1.2 Versión

**1.0** (`versionCode` 1), con `minSdk` 24 (Android 7.0) y `targetSdk` 37. Es la versión que se etiqueta como release del Sprint 1 sobre la rama `main` (tarea TR-10). Durante el sprint las pruebas corren sobre `develop`, y antes del etiquetado sobre `release`.

### 1.3 Descripción

Vinilos es un catálogo de álbumes, artistas y coleccionistas de música. La versión móvil replica la funcionalidad de la versión web y consume la API REST **BackVynils** (NestJS con PostgreSQL), que ya existe y no se modifica. La app sigue el patrón **MVVM** con **Repository** y **Service Adapter**, y su interfaz está construida con **Jetpack Compose**. En este sprint las pruebas verifican que un visitante pueda consultar el catálogo de álbumes y el detalle de un álbum.

### 1.4 Funcionalidades core

**Funcionalidad 1 — HU01 Consultar catálogo de álbumes** (5 puntos · responsable: Guerel García).
El visitante navega la lista de álbumes para escoger los que le interesan. La validación se enfoca en que la lista muestre portada, nombre, artista y año de cada álbum tal como los entrega `GET /albums`; en los estados de carga, error con reintento y lista vacía; y en la navegación hacia el detalle al tocar un álbum.

**Funcionalidad 2 — HU02 Consultar detalle de un álbum** (5 puntos · responsable: Juan Diego Bolaños).
El visitante amplía la información de un álbum. La validación se enfoca en que el detalle muestre portada, nombre, fecha de lanzamiento, género, sello discográfico y descripción según `GET /albums/{id}`; en el listado de artistas y de tracks (nombre y duración); en el mensaje cuando el álbum no tiene tracks; y en el regreso al catálogo.

**Fuera del alcance de este sprint:** las HU03 a HU08, las pruebas unitarias y de integración de componentes, el análisis de desempeño (Sprint 2), la accesibilidad y las pruebas de reconocimiento (Sprint 3) y la herramienta Kraken. Se incorporan en la estrategia de cada sprint.

### 1.5 Diagramas y modelos

**Diagrama de arquitectura bajo prueba.** El detalle de clases, paquetes y componentes está en la [arquitectura del Sprint 1](Sprint-1#arquitectura).

```mermaid
flowchart TB
    subgraph APP["App Android (bajo prueba)"]
        V["Vista (Jetpack Compose)<br/>Pantallas de catálogo y detalle"]
        VM["ViewModel<br/>Estado: cargando · éxito · vacío · error"]
        R["Repositorio<br/>Caché y decisión red / caché"]
        SA["Service Adapter<br/>Cliente HTTP y manejo de errores"]
        V -- eventos --> VM
        VM -. estado observable .-> V
        VM --> R --> SA
    end
    API[("BackVynils<br/>API REST · puerto 3000")]
    DB[("PostgreSQL<br/>datos semilla")]
    SA -- "HTTP / JSON" --> API --> DB
```

**Diagrama de contexto**

```mermaid
flowchart LR
    VIS["Visitante"] -->|"consulta catálogo y detalle"| APP["Vinilos móvil<br/>(sistema bajo prueba)"]
    QA["Equipo de pruebas<br/>(manual + Espresso)"] -->|"ejecuta escenarios"| APP
    APP -->|"GET /albums<br/>GET /albums/{id}"| BACK["BackVynils<br/>(API REST existente)"]
    BACK --- PG[("PostgreSQL")]
    MOCK["MockWebServer<br/>(solo en pruebas)"] -. "simula carga lenta,<br/>errores y lista vacía" .-> APP
```

**Modelo de datos (lo que usa el Sprint 1)**

```mermaid
erDiagram
    ALBUM ||--o{ TRACK : "tiene"
    ALBUM }o--o{ PERFORMER : "interpretado por"
    PERFORMER ||--|| MUSICIAN : "es un"
    PERFORMER ||--|| BAND : "o es una"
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
```

**Modelo de GUI.** Pantallas que cubre el sprint: **P01** Selección de perfil, **P02** Catálogo de álbumes (con sus estados cargando, vacío y error) y **P03** Detalle de álbum. El prototipo completo está en [Prototipo UX/UI](Prototipo-UX-UI) y el diseño por historia en [Diseño por historia](Diseno-por-Historia).

```mermaid
flowchart LR
    P01["P01 Selección de perfil"] -->|"Visitante"| P02["P02 Catálogo de álbumes<br/>HU01"]
    P02 -->|"toca un álbum"| P03["P03 Detalle de álbum<br/>HU02"]
    P03 -->|"cerrar / atrás"| P02
```

<img src="images/prototipo/P02-catalogo-visitante.png" width="240" alt="P02 Catálogo de álbumes"> <img src="images/prototipo/P03-detalle-album-visitante.png" width="240" alt="P03 Detalle de álbum">

---

## 2. Contexto de la estrategia de pruebas

### 2.1 Objetivos

Los objetivos del sprint siguen el criterio SMART (específicos, medibles, alcanzables, relevantes y temporales):

**[OBJ-01]:** Diseñar e implementar con Espresso, antes del domingo 1 de noviembre de 2026, el **100 %** de los escenarios E2E automatizados de HU01 y HU02 definidos en la [sección 5.4](#54-escenarios-e2e-automatizados) (15 escenarios), con una distribución aproximada de **60 % positivos, 30 % negativos y 10 % mixtos**, de modo que cada historia tenga sus propios escenarios automatizados.

**[OBJ-02]:** Cubrir el **100 % de los criterios de aceptación** de HU01 y HU02 con al menos un escenario automatizado, verificable en la [matriz de trazabilidad](#56-trazabilidad-con-los-criterios-de-aceptación).

**[OBJ-03]:** Ejecutar la suite automatizada completa en una **matriz de al menos tres niveles de API** (la mínima soportada, una intermedia y la más reciente) antes de crear el release, con el 100 % de los escenarios exitosos o con su defecto registrado.

**[OBJ-04]:** Ejecutar, antes del viernes 30 de octubre de 2026, el **100 % de los casos E2E manuales** de la [sección 5.5](#55-casos-e2e-manuales) (6 casos) y **una sesión exploratoria de 60 minutos por historia**, a cargo de un integrante distinto al autor de la historia, registrando todos los hallazgos.

**[OBJ-05]:** Reportar el **100 %** de los defectos como *issues* del repositorio, con pasos para reproducirlos, evidencia, dispositivo y severidad, y llegar al release con **0 defectos críticos o altos abiertos**.

### 2.2 Duración de la iteración de pruebas

La estrategia dura las **2 semanas del Sprint 1** (del 19 de octubre al 1 de noviembre de 2026) y se organiza en dos fases:

**Fase 1: preparación (semana 3, del 19 al 25 de octubre)**
- **Enfoque:** definir la estrategia, acordar los elementos de interacción de cada pantalla, configurar las herramientas de prueba en el proyecto (TR-04) y preparar el backend con datos conocidos.
- **Responsables:** responsable de la estrategia, autores de HU01 y HU02 y responsable de TR-04.
- **Entregables:** esta estrategia, el inventario de escenarios y el proyecto con las dependencias de prueba.

**Fase 2: implementación, ejecución y cierre (semana 4, del 26 de octubre al 1 de noviembre)**
- **Enfoque:** implementar y ejecutar los escenarios automatizados de cada HU, ejecutar los casos manuales y las sesiones exploratorias, correr la regresión en la matriz de dispositivos, reportar defectos y preparar el release.
- **Responsables:** todo el equipo.
- **Entregables:** scripts en Espresso, inventario de pruebas con resultados, defectos registrados como issues, APK y release etiquetado.

**Definición de la jornada de trabajo.** El equipo trabaja con dedicación parcial, como estudiantes de maestría:
- **Trabajo sincrónico:** la reunión obligatoria de los lunes (8:30 p. m. a 9:30 p. m.) y la sesión de cierre e integración del jueves o viernes, donde se revisan los resultados de las pruebas y los defectos abiertos.
- **Trabajo asincrónico:** diseño e implementación de escenarios, ejecución de pruebas y reporte de defectos, coordinados por Slack, con respuesta en máximo 12 horas en días hábiles ([acuerdos del equipo](Equipo-y-Acuerdos)).

**Gestión de actividades.** Las tareas de prueba son los issues `HUxx-06` y `TR-04` del [tablero](https://github.com/users/willihamer/projects/5), y avanzan así:
- **TO-DO:** escenario planeado.
- **Diseño:** escenarios y elementos de interacción definidos.
- **Implementación:** script en una rama `feature/*`.
- **Integración:** PR abierto hacia `develop`. El revisor corre las pruebas localmente y se integra con *Squash and merge*.
- **Pruebas:** ejecución en la matriz de dispositivos.
- **Done:** cumple la definición de terminado.

### 2.3 Presupuesto de pruebas y recursos

**Recursos humanos.** Los cuatro integrantes del equipo, con estos roles de prueba:

| Rol | Quién | Atributos y responsabilidades |
| :--- | :--- | :--- |
| Autor de la historia | HU01: Guerel García · HU02: Juan Diego Bolaños | Implementa los escenarios automatizados de su historia, los ejecuta antes de abrir el PR y asigna los `testTag` acordados. |
| Revisor del PR | Otro integrante, según el acuerdo de revisión por pares | Corre las pruebas localmente antes de aprobar la integración. |
| Probador manual y exploratorio | Un integrante distinto al autor de cada HU | Ejecuta los casos manuales y la sesión exploratoria, y reporta los hallazgos. |
| Responsable de la estrategia | Diego Buitrago | Mantiene la estrategia, el inventario, la trazabilidad y el resumen de resultados. |
| QA final | Guerel García | Verificación integral de los flujos antes de la demostración y README de instalación. |

**Recursos computacionales.** Todas las pruebas se ejecutan en los equipos del grupo, sin infraestructura en la nube:

| Recurso | Uso |
| :--- | :--- |
| Android Studio y emuladores (AVD) | Desarrollo y ejecución de las pruebas en la matriz de dispositivos. |
| Teléfono físico con Android 7.0 o superior (si algún integrante lo tiene) | Instalación del APK y casos manuales en hardware real. |
| Docker con BackVynils (`docker compose up`) | API en el puerto 3000 y PostgreSQL en el 5432, con los datos semilla. |
| GitHub (issues, tablero y wiki) | Reporte de defectos, seguimiento y evidencia. |

**Recursos económicos para outsourcing.** No se contratan servicios ni herramientas de terceros de pago. Las actividades se hacen dentro del equipo.

**Resumen general de presupuesto**

| Categoría | Detalle | Costo (USD) |
| :--- | :--- | :---: |
| Recursos humanos | Trabajo académico de los 4 integrantes | 0 |
| Recursos computacionales | Equipos propios, emuladores y Docker local | 0 |
| Outsourcing | No aplica | 0 |
| **Total** | | **0** |

---

## 3. TNT: técnicas, niveles y tipos de pruebas

La estrategia se enfoca en pruebas **funcionales a nivel de sistema y de aceptación**, de extremo a extremo: se ejercita la aplicación como la usaría una persona, desde la pantalla hasta la API.

| Nivel | Tipo | Técnica | Descripción | Objetivo (ID) |
| :--- | :--- | :--- | :--- | :---: |
| **Sistema** | Funcional, caja negra, positiva | **E2E automatizada con Espresso contra el backend real** | Escenarios que recorren cada historia completa: pantalla → ViewModel → repositorio → Service Adapter → HTTP → BackVynils con datos semilla conocidos. Verifican que lo que muestra la app coincida con lo que devuelve la API. | [OBJ-01], [OBJ-02] |
| **Sistema** | Funcional, caja negra, negativa y mixta | **E2E automatizada con Espresso contra un servidor simulado (MockWebServer)** | Escenarios de carga lenta, error del servidor (500), recurso inexistente (404) y lista vacía, que no se pueden provocar de forma estable con el backend real. Incluyen el flujo de reintento. | [OBJ-01], [OBJ-02] |
| **Sistema** | Funcional, caja negra, mixta | **Pruebas de navegación** | Perfil → catálogo → detalle → regreso, con el botón de cierre y la tecla atrás del sistema. | [OBJ-01] |
| **Sistema** | Funcional, caja negra, positiva y negativa | **E2E manuales guiadas por casos** | Casos paso a paso con resultado esperado, que cubren lo que no conviene automatizar: instalación del APK, pérdida real de conexión, rotación de pantalla y fidelidad con el prototipo. | [OBJ-04], [OBJ-05] |
| **Sistema** | Funcional, caja negra, exploratoria | **Sesiones exploratorias manuales** basadas en heurísticas | Una sesión de 60 minutos por historia, con una carta de exploración, para detectar fallos visuales, de usabilidad y de comportamiento inesperado. | [OBJ-04], [OBJ-05] |
| **Sistema** | Compatibilidad | **Regresión en matriz de dispositivos** | La suite completa se ejecuta en varios niveles de API y tamaños de pantalla antes de cada release, y al integrar cada PR en el dispositivo del revisor. | [OBJ-03], [OBJ-05] |
| **Aceptación** | Funcional, caja negra, mixta | **Verificación de criterios de aceptación con el APK** | El QA final recorre cada historia con el APK del release, desde la perspectiva del visitante, y confirma cada criterio de aceptación antes de la demostración. | [OBJ-02], [OBJ-04] |

**Herramienta de automatización: Espresso.** La iteración pide pruebas "con Espresso/Kraken" y en sus instrucciones nombra explícitamente Espresso, así que el equipo automatiza **solo con Espresso**: está integrado con el proyecto, corre con JUnit desde Android Studio y no requiere infraestructura adicional. Kraken queda fuera de este sprint.

**Espresso en una interfaz con Jetpack Compose.** El codelab del curso localiza las vistas con `onView(withId(...))`, que funciona con layouts XML. Como la interfaz de Vinilos está hecha en Compose, los elementos se localizan con las APIs de pruebas de Compose (`ui-test-junit4`), que ya están en el proyecto. Siguen el mismo modelo del codelab y se sincronizan con Espresso:

| Concepto del codelab (Espresso) | Equivalente en Compose | Ejemplo |
| :--- | :--- | :--- |
| `ActivityScenarioRule<MainActivity>` | `createAndroidComposeRule<MainActivity>()` | Lanza la Activity antes de cada prueba |
| `onView(ViewMatcher)` | `onNodeWithTag(...)`, `onNodeWithText(...)` | Localiza un elemento |
| `ViewAction` con `perform()` | `performClick()`, `performScrollToNode(...)` | Interactúa con el elemento |
| `ViewAssertion` con `check()` | `assertIsDisplayed()`, `assertTextContains(...)` | Valida el resultado |
| `withId(R.id.x)` | `testTag("x")` en el composable | Identificador estable del elemento |

Las acciones del sistema, como la tecla atrás (`Espresso.pressBack()`), siguen usando Espresso.

---

## 4. Distribución de esfuerzo

**Descripción de la estrategia de distribución.** El esfuerzo se concentra en la **automatización E2E a nivel de sistema**, porque es lo que garantiza que cada historia tenga escenarios repetibles para la regresión de los siguientes sprints. Se complementa con pruebas manuales guiadas, exploración y la verificación de aceptación con el APK. La primera semana se dedica a preparar el terreno: la estrategia, los elementos de interacción y las herramientas. La segunda concentra la implementación, la ejecución y el cierre. Los autores automatizan su propia historia y otro integrante la prueba manualmente, para tener una mirada independiente.

**Proporción del esfuerzo de pruebas por técnica**

| Técnica | Proporción |
| :--- | :---: |
| Automatización E2E con Espresso (diseño, implementación y ejecución) | 55 % |
| E2E manuales guiadas y verificación de aceptación | 15 % |
| Sesiones exploratorias | 10 % |
| Regresión en la matriz de dispositivos | 10 % |
| Gestión de defectos y reporte de resultados | 10 % |

**Cronograma y actividades**

| Semana | Fase / Actividad | Recurso asignado | Tiempo asignado (proporción del esfuerzo de pruebas del sprint) | Recursos computacionales activos |
| :--- | :--- | :--- | :---: | :--- |
| **Semana 3** (19–25 oct.) | **Preparación:** estrategia de pruebas, elementos de interacción y `testTag` de P01, P02 y P03, inventario de escenarios, configuración de Espresso, pruebas de Compose y MockWebServer (TR-04), backend en Docker. | Responsable de la estrategia, autores de HU01 y HU02, responsable de TR-04 | 30 % | Equipos locales, Android Studio, emulador API 24, Docker con BackVynils |
| **Semana 4** (26–29 oct.) | **Implementación y ejecución:** escenarios automatizados de HU01 (`HU01-06`) y HU02 (`HU02-06`), casos manuales y sesiones exploratorias cruzadas, reporte de defectos. | Autores de HU01 y HU02 (automatización), probadores cruzados (manual y exploratoria) | 45 % | Emuladores API 24 y API más reciente, Docker con BackVynils, MockWebServer |
| **Semana 4** (30 oct.–1 nov.) | **Regresión y cierre:** suite completa en la matriz de dispositivos, verificación de aceptación con el APK, corrección y re-ejecución de defectos, inventario con resultados, release y APK. | Todo el equipo, QA final, responsable de TR-10 | 25 % | Matriz de emuladores, dispositivo físico (si hay), Docker con BackVynils |

---

## 5. Diseño de las pruebas

### 5.1 Entorno y datos de prueba

| Elemento | Definición |
| :--- | :--- |
| **Backend** | BackVynils en Docker (`docker compose up`). Desde el emulador la API responde en `http://10.0.2.2:3000/`. |
| **Datos** | Al iniciar, el backend ejecuta automáticamente la migración `DataSetup`, que carga los datos semilla. Para volver a un estado conocido antes de cada ciclo se ejecuta `sql/data.sql` del repositorio BackVynils. |
| **Servidor simulado** | MockWebServer (OkHttp) dentro de `androidTest`, para forzar respuestas lentas, errores y listas vacías. **Requisito para la arquitectura:** la URL base de la API debe poder reemplazarse en las pruebas. |
| **Sincronización** | Un `IdlingResource` registrado en Espresso marca las peticiones en curso, para no usar esperas fijas. Como respaldo, `waitUntil` de las pruebas de Compose. |
| **Animaciones** | Desactivadas en el dispositivo de pruebas, como indica el codelab (sección 6.3). |

**Datos semilla que usan los escenarios**

| Álbum (id) | Género · sello | Artista | Tracks |
| :--- | :--- | :--- | :--- |
| Buscando América (100) | Salsa · Elektra | Rubén Blades | Decisiones (5:05), Desapariciones (6:29) |
| Poeta del pueblo (101) | Salsa · Elektra | Rubén Blades | Ninguno |
| A Night at the Opera (102) | Rock · EMI | Queen | Ninguno |
| A Day at the Races (103) | Rock · EMI | Queen | Ninguno |

### 5.2 Matriz de dispositivos

El `minSdk` del proyecto es **API 24 (Android 7.0)**, decidido en la [planeación del Sprint 1](Acta-Semana-3#4-decisiones-y-acuerdos) (ver el riesgo en la [sección 8](#8-riesgos-y-supuestos)).

| Nivel de API | Dispositivo | Pruebas |
| :--- | :--- | :--- |
| API 24 (Android 7.0) | Emulador de pantalla pequeña | Suite automatizada completa |
| API intermedia (por ejemplo, API 30) | Emulador de pantalla estándar | Suite automatizada completa |
| API más reciente (`targetSdk` 37) | Emulador de pantalla estándar | Suite automatizada completa |
| La que tenga el equipo | Teléfono físico (si hay) | Casos manuales con el APK del release |

### 5.3 Elementos de interacción

Como en el paso 3 del codelab, antes de automatizar se definen los elementos con los que interactúan las pruebas. En Compose se identifican con `Modifier.testTag(...)`. Esta tabla es el **contrato entre quien implementa la pantalla y quien la prueba**: los autores de HU01 y HU02 asignan estos `testTag` en sus composables.

| Pantalla | Elemento | `testTag` |
| :--- | :--- | :--- |
| P01 Selección de perfil | Botón "Visitante" | `profile_visitor_button` |
| P02 Catálogo | Lista de álbumes | `album_list` |
| P02 Catálogo | Tarjeta de un álbum | `album_card_{id}` |
| P02 Catálogo | Portada · nombre · artista · año dentro de la tarjeta | `album_cover` · `album_name` · `album_artist` · `album_year` |
| P02 Catálogo | Indicador de carga | `loading_indicator` |
| P02 Catálogo | Mensaje de error y botón reintentar | `error_message` · `retry_button` |
| P02 Catálogo | Estado vacío | `empty_state` |
| P03 Detalle | Contenedor del detalle | `album_detail` |
| P03 Detalle | Portada · nombre · fecha · género · sello · descripción | `detail_cover` · `detail_name` · `detail_release_date` · `detail_genre` · `detail_record_label` · `detail_description` |
| P03 Detalle | Artista del álbum | `performer_item` |
| P03 Detalle | Track (nombre y duración) | `track_item` · `track_name` · `track_duration` |
| P03 Detalle | Mensaje "sin tracks" | `no_tracks_message` |
| P03 Detalle | Botón cerrar | `close_button` |

### 5.4 Escenarios E2E automatizados

Tipo: **P** positivo, **N** negativo, **M** mixto (falla y luego se recupera). Datos: **Real** (BackVynils con datos semilla) o **Mock** (MockWebServer).

| ID | Historia | Escenario | Tipo | Datos |
| :--- | :---: | :--- | :---: | :---: |
| PE-TR-01 | — | El visitante elige su perfil y llega al catálogo. | P | Real |
| PE-HU01-01 | HU01 | El catálogo muestra los 4 álbumes del backend: se recorre la lista con desplazamiento y aparece cada uno de los álbumes que devuelve `GET /albums`. | P | Real |
| PE-HU01-02 | HU01 | La tarjeta de *Buscando América* muestra portada, nombre, artista (Rubén Blades) y año (1984). | P | Real |
| PE-HU01-03 | HU01 | Mientras la respuesta tarda, se ve el indicador de carga y luego el catálogo. | P | Mock |
| PE-HU01-04 | HU01 | Ante un error 500 se muestran el mensaje de error y el botón de reintentar. | N | Mock |
| PE-HU01-05 | HU01 | Tras un error, tocar reintentar vuelve a pedir los datos y muestra el catálogo. | M | Mock |
| PE-HU01-06 | HU01 | Con una lista vacía se muestra el estado vacío. | N | Mock |
| PE-HU01-07 | HU01 | Tocar un álbum abre su detalle. | P | Real |
| PE-HU02-01 | HU02 | El detalle de *Buscando América* muestra portada, nombre, fecha (1 de agosto de 1984), género (Salsa), sello (Elektra) y descripción. | P | Real |
| PE-HU02-02 | HU02 | El detalle lista los artistas del álbum (Rubén Blades). | P | Real |
| PE-HU02-03 | HU02 | El detalle lista los tracks con nombre y duración (*Decisiones* 5:05 y *Desapariciones* 6:29). | P | Real |
| PE-HU02-04 | HU02 | Un álbum sin tracks (*Poeta del pueblo*) muestra el mensaje que lo indica. | N | Real |
| PE-HU02-05 | HU02 | Cerrar el detalle o presionar atrás regresa al catálogo. | P | Real |
| PE-HU02-06 | HU02 | Ante un error al cargar el detalle se puede reintentar y se muestra el álbum. | M | Mock |
| PE-HU02-07 | HU02 | Un álbum inexistente (404) muestra un mensaje de error sin cerrar la aplicación. | N | Mock |

**Distribución:** 9 positivos (60 %), 4 negativos (27 %) y 2 mixtos (13 %), cercana a la proporción 60/30/10 de [OBJ-01]. Cada historia tiene 7 escenarios propios.

### 5.5 Casos E2E manuales

Se ejecutan con el APK, en emulador o dispositivo físico, y su resultado se registra en el inventario.

| ID | Historia | Caso | Resultado esperado | Tipo |
| :--- | :---: | :--- | :--- | :---: |
| PM-01 | — | Instalar el APK del release en un dispositivo limpio y abrir la app. | La app se instala y abre en la selección de perfil, sin errores. | P |
| PM-02 | HU01 | Recorrer el catálogo completo y compararlo con el prototipo (P02). | Se ven los 4 álbumes con portada, nombre, artista y año, según el diseño. | P |
| PM-03 | HU01 | Abrir el catálogo en modo avión, luego activar la red y tocar reintentar. | Se ve el mensaje de error; al reintentar con red aparece el catálogo. | M |
| PM-04 | HU02 | Abrir el detalle de *Buscando América* y de *Poeta del pueblo*, y compararlos con el prototipo (P03). | El primero muestra sus 2 tracks; el segundo, el mensaje de "sin tracks". | P |
| PM-05 | HU01, HU02 | Rotar la pantalla en el catálogo y en el detalle. | La pantalla conserva su contenido sin cerrarse ni mostrar errores. | P |
| PM-06 | HU01, HU02 | Navegar del catálogo al detalle y volver con la tecla atrás del sistema; volver a presionar atrás. | Se regresa al catálogo y luego la app sale sin cierre inesperado. | P |

**Cartas de las sesiones exploratorias (60 minutos cada una)**
- **HU01:** desplazamiento rápido en la lista, rotación durante la carga, pérdida de conexión a mitad de la carga, reintentos repetidos y abrir y cerrar varios álbumes seguidos.
- **HU02:** descripciones largas, álbumes de músico y de banda, álbumes con y sin tracks, y navegación de ida y vuelta desde distintos álbumes.

### 5.6 Trazabilidad con los criterios de aceptación

| Historia | Criterio de aceptación | Escenarios automatizados | Casos manuales |
| :---: | :--- | :--- | :--- |
| HU01 | La lista muestra portada, nombre, artista y año. | PE-HU01-01, PE-HU01-02, PE-HU01-06 | PM-02 |
| HU01 | Hay indicador de carga y, si falla, un mensaje con opción de reintentar. | PE-HU01-03, PE-HU01-04, PE-HU01-05 | PM-03 |
| HU01 | Al tocar un álbum se navega a su detalle. | PE-HU01-07 | PM-06 |
| HU02 | Se muestran portada, nombre, fecha, género, sello y descripción. | PE-HU02-01 | PM-04 |
| HU02 | Se listan los artistas y los tracks (nombre y duración). | PE-HU02-02, PE-HU02-03 | PM-04 |
| HU02 | Si el álbum no tiene tracks, se muestra un mensaje. | PE-HU02-04 | PM-04 |
| HU02 | Complementarios: regreso al catálogo y errores de carga. | PE-HU02-05, PE-HU02-06, PE-HU02-07 | PM-05, PM-06 |

### 5.7 Criterios de entrada y salida

| Momento | Criterios |
| :--- | :--- |
| **Entrada** | La historia está implementada en su rama `feature/HUxx-...`, el proyecto compila en local, el backend está arriba con los datos semilla y las dependencias de prueba están configuradas (TR-04). |
| **Integración de un PR a `develop`** | Los escenarios de la historia pasan para el autor y para el revisor. El PR indica qué escenarios cubre y referencia su issue. |
| **Salida (release)** | El 100 % de los escenarios automatizados pasa en la matriz de dispositivos o tiene su defecto registrado, los casos manuales están ejecutados, no hay defectos críticos ni altos abiertos, el inventario tiene los resultados y el APK está en el repositorio. |

---

## 6. Implementación con Espresso

### 6.1 Convenciones

| Elemento | Convención |
| :--- | :--- |
| Ubicación | `app/src/androidTest/java/com/example/vinilosapp/e2e/` |
| Una clase por historia | `HU01CatalogoAlbumesTest`, `HU02DetalleAlbumTest` y `NavegacionPerfilTest` |
| Nombre del método | Describe el escenario y lleva su ID en un comentario, por ejemplo `catalogoMuestraLosCuatroAlbumes()` para `// PE-HU01-01` |
| Anotaciones | `@LargeTest` y `@RunWith(AndroidJUnit4::class)` en la clase, la regla de la Activity con `@get:Rule` y `@Before` para preparar los datos, como en el codelab |
| Selectores | `testTag` de la [sección 5.3](#53-elementos-de-interacción); texto visible solo para validar datos |
| Esperas | `IdlingResource` o `waitUntil`; nunca `Thread.sleep` |

### 6.2 Ejemplo de escenario

```kotlin
@LargeTest
@RunWith(AndroidJUnit4::class)
class HU01CatalogoAlbumesTest {

    @get:Rule
    val composeRule = createAndroidComposeRule<MainActivity>()

    @Before
    fun entrarComoVisitante() {
        composeRule.onNodeWithTag("profile_visitor_button").performClick()
    }

    // PE-HU01-01
    @Test
    fun catalogoMuestraLosCuatroAlbumes() {
        composeRule.waitUntil(timeoutMillis = 10_000) {
            composeRule.onAllNodesWithTag("album_list").fetchSemanticsNodes().isNotEmpty()
        }
        listOf("Buscando América", "Poeta del pueblo", "A Night at the Opera", "A Day at the Races")
            .forEach { nombre ->
                composeRule.onNodeWithTag("album_list").performScrollToNode(hasText(nombre))
                composeRule.onNodeWithText(nombre).assertIsDisplayed()
            }
    }

    // PE-HU01-07
    @Test
    fun tocarAlbumAbreSuDetalle() {
        composeRule.onNodeWithText("Buscando América").performClick()
        composeRule.onNodeWithTag("album_detail").assertIsDisplayed()
        Espresso.pressBack()
        composeRule.onNodeWithTag("album_list").assertIsDisplayed()
    }
}
```

En Compose las listas largas (`LazyColumn`) solo dibujan los elementos visibles, así que para verificar un álbum primero se desplaza la lista hasta él (`performScrollToNode`). No se cuentan las tarjetas en pantalla.

### 6.3 Ejecución

1. Levantar el backend: `docker compose up` en el repositorio BackVynils.
2. Desactivar las animaciones del emulador o dispositivo, como indica el codelab:
   ```bash
   adb shell settings put global window_animation_scale 0.0
   adb shell settings put global transition_animation_scale 0.0
   adb shell settings put global animator_duration_scale 0.0
   ```
3. Ejecutar las pruebas:
   - **Desde Android Studio:** clic derecho sobre la clase de pruebas, opción *Run*.
   - **Desde consola:** `./gradlew connectedDebugAndroidTest`.
4. Revisar los resultados en el panel de Android Studio o en el reporte HTML que genera Gradle en `app/build/reports/androidTests/connected/`.

---

## 7. Gestión de defectos y reporte de resultados

### 7.1 Reporte de defectos

Los defectos se reportan como **issues** del repositorio con el label `bug`, el label de su historia (`HU01`, `HU02`) y el milestone Sprint 1. Se consultan con el filtro de [issues con label `bug`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=label%3Abug).

**Formato del reporte**
- **Título:** `[BUG][HU01] Descripción corta del fallo`.
- **Pasos para reproducir**, numerados.
- **Resultado esperado** y **resultado obtenido**.
- **Entorno:** dispositivo o emulador, versión de Android y rama o versión de la app.
- **Evidencia:** captura de pantalla o video.
- **Origen:** ID del escenario o caso que lo detectó (por ejemplo, PE-HU01-04 o PM-03), o "exploratoria".
- **Severidad:**

| Severidad | Descripción | Ejemplo |
| :--- | :--- | :--- |
| **Crítica** | La app se cierra o impide usar una historia completa. | Cierre inesperado al abrir el catálogo. |
| **Alta** | Una funcionalidad de la historia falla o muestra datos incorrectos. | El detalle muestra los tracks de otro álbum. |
| **Media** | Falla parcial con una alternativa razonable. | El reintento exige tocar dos veces. |
| **Baja** | Defecto visual o de texto sin impacto en la función. | Margen u ortografía incorrectos. |

Cuando se corrige un defecto, el PR lo cierra con `Closes #<n>` y el escenario afectado se vuelve a ejecutar en la matriz.

### 7.2 Reporte de resultados

La [ejecución de integración del 31 de octubre de 2026](Resultados-de-Pruebas-2026-10-31) incluye la trazabilidad de los escenarios de HU01 y HU02, además de comprobaciones de HU03 y HU04. El informe distingue resultados automatizados, evidencias y casos manuales pendientes.

Al cierre del sprint los resultados se publican en la wiki, en la sección de [artefactos de prueba del Sprint 1](Sprint-1#artefactos-de-prueba):
- **Inventario de pruebas:** cada escenario y caso con su resultado por dispositivo (✅ pasa, ❌ falla con el enlace a su issue).
- **Resumen:** escenarios ejecutados, porcentaje de éxito por dispositivo y defectos encontrados por severidad y por estado (abiertos o cerrados).
- **Evidencia de ejecución:** captura del panel de resultados de Android Studio o del reporte HTML de Gradle.

---

## 8. Riesgos y supuestos

| Riesgo o supuesto | Mitigación |
| :--- | :--- |
| El enunciado indica que la app se probará desde Android Lollipop (API 21), y la rúbrica evalúa que no falle "iniciando en la versión L". El equipo fijó `minSdk` 24, así que el APK no se instala en API 21 a 23. | La decisión está en el [acta de la semana 3](Acta-Semana-3#4-decisiones-y-acuerdos). Se confirma con el equipo docente antes del release. Si exigen API 21, se ajusta el `minSdk` y se agrega API 21 a la matriz. |
| La interfaz está en Compose y los selectores clásicos de Espresso (`withId`) no la encuentran. | Usar las APIs de pruebas de Compose ([sección 3](#3-tnt-técnicas-niveles-y-tipos-de-pruebas)) y el contrato de `testTag` ([sección 5.3](#53-elementos-de-interacción)). |
| La fecha `1984-08-01` puede mostrarse un día antes por la zona horaria al convertirla. | PE-HU02-01 verifica explícitamente el día mostrado. |
| Las portadas son URLs externas que pueden fallar o tardar. | Las pruebas validan que exista el espacio de la portada, no que la imagen haya cargado. Se define una imagen de respaldo para el error. |
| Pruebas intermitentes (*flaky*) por la red, las animaciones o el emulador. | Animaciones desactivadas, sincronización con `IdlingResource` o `waitUntil` y repetición local antes de reportar un defecto. |
| Los datos del backend cambian entre ciclos. | Restablecer con `sql/data.sql` antes de cada ciclo. En el Sprint 1 solo se leen datos, así que no hay escrituras que alteren el estado. |
| La URL base de la API no se puede reemplazar en las pruebas. | Es un requisito para la arquitectura (TR-02): sin él no se pueden ejecutar los escenarios con MockWebServer. |
| El servidor usa HTTP sin cifrar. | Permitir tráfico en claro solo hacia los hosts de desarrollo en la configuración de red de la app. |

---

## 9. Artefactos de prueba

| Artefacto | Dónde está |
| :--- | :--- |
| Estrategia de pruebas | Esta página |
| Inventario de pruebas con resultados | Sección de [artefactos de prueba del Sprint 1](Sprint-1#artefactos-de-prueba) |
| Scripts y casos en Espresso | `app/src/androidTest/java/com/example/vinilosapp/e2e/` en el repositorio |
| Reportes de defectos | [Issues con label `bug`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=label%3Abug) |
