# 🧪 Estrategia de pruebas — Sprint 1

Estrategia de pruebas continuas de la iteración 1 de **Vinilos móvil** (HU01 y HU02). Se enfoca en **pruebas E2E manuales y automatizadas con Espresso**, tal como pide la iteración. Forma parte de la sección [Sprint 1](Sprint-1#estrategia-de-pruebas).

| | |
| :--- | :--- |
| **Sprint** | Sprint 1 · lunes 19 de octubre al domingo 1 de noviembre de 2026 (semanas 3 y 4) |
| **Historias bajo prueba** | HU01 Consultar catálogo de álbumes · HU02 Consultar detalle de un álbum |
| **Herramienta de automatización** | Espresso (AndroidX Test) |
| **Responsable de la estrategia** | Diego Buitrago (ver [acta de la semana 3](Acta-Semana-3)) |
| **Artefactos relacionados** | [Backlog](Backlog-de-Producto) · [Diseño por historia](Diseno-por-Historia) · [Prototipo UX/UI](Prototipo-UX-UI) · [Issues de defectos](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=label%3Abug) |

---

## 1. Aplicación bajo pruebas

### 1.1 Nombre

Vinilos móvil — aplicación Android nativa en Kotlin del grupo 12 (MISW4203).

### 1.2 Versión

Release del Sprint 1, que se etiqueta sobre la rama `main` al cierre del sprint (tarea TR-10). Las pruebas se ejecutan sobre la rama `develop` durante el sprint y sobre la rama `release` antes del etiquetado.

### 1.3 Descripción

Vinilos es un catálogo de álbumes, artistas y coleccionistas de música. La versión móvil replica la funcionalidad de la versión web y consume la API REST **BackVynils** (NestJS con PostgreSQL). Se construye con arquitectura **MVVM**, **Repository** y **Service Adapter**. Las pruebas del Sprint 1 verifican que el visitante pueda consultar el catálogo y el detalle de un álbum.

### 1.4 Funcionalidades core del sprint

**HU01 — Consultar catálogo de álbumes** (5 puntos, responsable Guerel García).
El visitante navega la lista de álbumes para escoger los que le interesan.
- La lista muestra portada, nombre, artista y año de lanzamiento de cada álbum.
- Mientras carga se ve un indicador de progreso. Si la petición falla se muestra un mensaje y la opción de reintentar.
- Al tocar un álbum se navega a su detalle (HU02).

**HU02 — Consultar detalle de un álbum** (5 puntos, responsable Juan Diego Bolaños).
El visitante amplía la información de un álbum.
- Se muestran portada, nombre, fecha de lanzamiento, género, sello discográfico y descripción.
- Se listan los artistas del álbum y sus tracks (nombre y duración).
- Si el álbum no tiene tracks se muestra un mensaje que lo indica.

Las funcionalidades de los sprints siguientes (artistas, coleccionistas, crear álbum y asociar tracks) quedan **fuera del alcance** de esta estrategia y se incorporan en la estrategia de cada sprint.

### 1.5 Diagramas y modelos

**Diagrama de arquitectura bajo prueba**

```mermaid
flowchart TB
    subgraph APP["App Android (bajo prueba)"]
        V["Vista<br/>Pantallas del catálogo y del detalle"]
        VM["ViewModel<br/>Estado: cargando · éxito · vacío · error"]
        R["Repositorio<br/>Caché y decisión red / caché"]
        SA["Service Adapter<br/>Cliente HTTP y manejo de errores"]
        V -- eventos --> VM
        VM -. LiveData / estado .-> V
        VM --> R --> SA
    end
    API[("BackVynils<br/>API REST · puerto 3000")]
    DB[("PostgreSQL<br/>datos de prueba")]
    SA -- "HTTP / JSON" --> API --> DB
```

**Diagrama de contexto**

```mermaid
flowchart LR
    VIS["Visitante"] -->|"consulta catálogo y detalle"| APP["Vinilos móvil<br/>(sistema bajo prueba)"]
    QA["Equipo de pruebas<br/>(manual + Espresso)"] -->|"ejecuta escenarios"| APP
    APP -->|"GET /albums<br/>GET /albums/{id}"| BACK["BackVynils<br/>(API REST existente, no se modifica)"]
    BACK --- PG[("PostgreSQL")]
    MOCK["MockWebServer<br/>(solo en pruebas)"] -. "simula carga lenta,<br/>errores y lista vacía" .-> APP
```

**Modelo de datos (solo lo que usa el Sprint 1)**

```mermaid
erDiagram
    ALBUM ||--o{ TRACK : "tiene"
    ALBUM }o--o{ PERFORMER : "interpretado por"
    PERFORMER ||--|| MUSICIAN : "es un"
    PERFORMER ||--|| BAND : "o es una"
    BAND ||--o{ MUSICIAN : "integra"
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

**Modelo de GUI**

Pantallas que cubre el sprint: **P01** Selección de perfil, **P02** Catálogo de álbumes (con sus estados cargando, vacío y error) y **P03** Detalle de álbum. El prototipo completo está en [Prototipo UX/UI](Prototipo-UX-UI) y el diseño de cada historia en [Diseño por historia](Diseno-por-Historia).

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

Los objetivos siguen el criterio SMART (específicos, medibles, alcanzables, relevantes y temporales) para las dos semanas del sprint.

| ID | Objetivo |
| :--- | :--- |
| **OBJ-01** | Diseñar e implementar con Espresso, antes del domingo 1 de noviembre de 2026, el **100 %** de los escenarios E2E de HU01 y HU02 definidos en el [inventario planeado](#53-escenarios-e2e-planeados) (15 escenarios), con una distribución aproximada de **60 % positivos, 30 % negativos y 10 % mixtos**. |
| **OBJ-02** | Garantizar la **trazabilidad completa**: cada criterio de aceptación de HU01 y HU02 queda cubierto por al menos un escenario automatizado (ver la [matriz de trazabilidad](#54-trazabilidad-con-los-criterios-de-aceptación)). |
| **OBJ-03** | Ejecutar la suite completa en una **matriz de al menos 3 niveles de API** (desde API 24) antes de crear el release, con el 100 % de los escenarios exitosos o con su defecto registrado. |
| **OBJ-04** | Realizar al menos **una sesión exploratoria manual de 60 minutos por historia** antes del jueves 29 de octubre de 2026, a cargo de un integrante distinto al autor de la historia, y registrar todos los hallazgos. |
| **OBJ-05** | Registrar el **100 %** de los defectos como *issues* del repositorio con pasos para reproducirlos, evidencia, dispositivo y severidad, y llegar al release con **0 defectos críticos o altos abiertos**. |

### 2.2 Duración y fases

| Fase | Fechas | Enfoque | Entregables |
| :--- | :--- | :--- | :--- |
| **Fase 1: preparación** | Semana 3 (lun. 19 – dom. 25 oct.) | Definir la estrategia, configurar Espresso y la estructura de pruebas (TR-04), preparar el backend con datos de prueba, diseñar el inventario de escenarios. | Esta estrategia en la wiki, proyecto con dependencias de prueba, inventario planeado. |
| **Fase 2: ejecución y cierre** | Semana 4 (lun. 26 oct. – dom. 1 nov.) | Implementar y ejecutar los escenarios de cada HU, sesiones exploratorias, ejecución en la matriz de dispositivos, registro de defectos, QA final y release. | Scripts en Espresso, inventario de pruebas, reporte de defectos, APK y release etiquetado. |

**Cadencia de trabajo.** Reunión de sincronización los lunes (8:30 p. m. a 9:30 p. m.) y sesión de cierre e integración el jueves o viernes, según el [contrato del equipo](Equipo-y-Acuerdos). Cada Pull Request a `develop` incluye los escenarios de su historia y se integra con *Squash and merge*, después de que el revisor corre las pruebas localmente.

### 2.3 Recursos y presupuesto

**Recursos humanos.** Cuatro integrantes del equipo, con estos roles de prueba:

| Rol | Quién | Responsabilidad |
| :--- | :--- | :--- |
| Autor de la historia | Responsable de cada HU (HU01: Guerel García · HU02: Juan Diego Bolaños) | Implementa los escenarios Espresso de su historia y los ejecuta antes de abrir el PR. |
| Revisor | Otro integrante, según el acuerdo de revisión por pares | Corre las pruebas localmente al revisar el PR. |
| Probador exploratorio | Un integrante distinto al autor de la HU | Hace la sesión exploratoria manual y registra los hallazgos. |
| Responsable de la estrategia | Diego Buitrago | Mantiene esta estrategia, el inventario de pruebas y la trazabilidad. |
| QA final | Guerel García | Verificación integral de los flujos antes de la demostración y README de instalación. |

**Recursos computacionales.** No se usa infraestructura de pago. Todo se ejecuta en los equipos del grupo:

| Recurso | Uso |
| :--- | :--- |
| Android Studio y emuladores (AVD) | Ejecución de las pruebas en la matriz de dispositivos. |
| Teléfono físico Android (si algún integrante lo tiene con API 24 o superior) | Verificación del APK en hardware real. |
| Docker (`docker compose up` en BackVynils) | Backend local en el puerto 3000 con PostgreSQL en el 5432, cargado con `sql/data.sql`. |
| GitHub (issues, tablero y wiki) | Reporte de defectos y evidencia. |

**Presupuesto.**

| Categoría | Detalle | Costo (USD) |
| :--- | :--- | :---: |
| Recursos humanos | Trabajo académico del equipo, sin remuneración | 0 |
| Recursos computacionales | Equipos propios, emuladores y Docker local | 0 |
| Outsourcing | No se contrata ni se usa software de terceros de pago | 0 |
| **Total** | | **0** |

---

## 3. TNT: técnicas, niveles y tipos de pruebas

El sprint se concentra en pruebas **funcionales de sistema de extremo a extremo**: se ejercita la aplicación como la usaría una persona, desde la pantalla hasta la API.

| Nivel | Tipo | Técnica | Descripción | Objetivo |
| :--- | :--- | :--- | :--- | :---: |
| **Sistema** | Funcional, caja negra, exploratoria | **Sesiones exploratorias manuales** basadas en heurísticas | Sesiones acotadas de 60 minutos por historia, con una carta de exploración (qué explorar, en qué dispositivo). Se buscan fallos visuales, de usabilidad y de comportamiento inesperado con pruebas positivas y negativas. | OBJ-04, OBJ-05 |
| **Sistema** | Funcional, caja negra, positiva | **Automatización E2E con Espresso** contra el backend real | Escenarios que recorren la historia completa (pantalla → ViewModel → repositorio → Service Adapter → HTTP → BackVynils con los datos de `data.sql`). Verifican que lo mostrado coincida con lo que devuelve la API. | OBJ-01, OBJ-02 |
| **Sistema** | Funcional, caja negra, negativa y mixta | **Automatización E2E con Espresso** contra un servidor simulado (*MockWebServer*) | Escenarios de carga lenta, error de servidor (500), recurso inexistente (404) y lista vacía, que no se pueden provocar de forma estable con el backend real. Cubren también el flujo de reintento. | OBJ-01, OBJ-02 |
| **Sistema** | Funcional, caja negra, mixta | **Pruebas de navegación** entre pantallas | Perfil → catálogo → detalle → regreso, incluida la tecla atrás y la rotación de pantalla. | OBJ-01 |
| **Sistema** | Compatibilidad | **Ejecución en matriz de dispositivos** | La misma suite se corre en distintos niveles de API y tamaños de pantalla antes del release, y el APK se instala y se recorre manualmente. | OBJ-03 |
| **Sistema** | Funcional, caja negra, positiva | **Consistencia de datos entre la UI y la API** | El escenario compara lo que muestra la pantalla (cantidad de álbumes, tracks, fechas) con la respuesta de `GET /albums` y `GET /albums/{id}`. | OBJ-01, OBJ-02 |

**Herramienta: Espresso.** La iteración pide pruebas "con Espresso/Kraken" y nombra de forma explícita Espresso, así que el equipo automatiza **solo con Espresso**, que está integrado con el proyecto y con Android Studio. Kraken queda fuera de este sprint y se puede evaluar más adelante si el curso lo requiere.

**Nota sobre Jetpack Compose.** El equipo definió la interfaz con Jetpack Compose en la planeación del sprint. En ese caso, los componentes se localizan con las APIs de pruebas de Compose (`createAndroidComposeRule`), que comparten con Espresso el mecanismo de sincronización, y Espresso se usa para las acciones del sistema (tecla atrás, rotación). Los elementos relevantes llevan `testTag` o `contentDescription` para poder localizarlos.

---

## 4. Distribución de esfuerzo

El esfuerzo se concentra en la automatización E2E y se complementa con revisión exploratoria manual y la verificación en dispositivos.

| Semana | Actividad | Responsable | Entregable |
| :---: | :--- | :--- | :--- |
| 3 | Definir la estrategia y el inventario de escenarios | Diego Buitrago | Esta página |
| 3 | Configurar Espresso, `MockWebServer`, `IdlingResource` y la estructura `androidTest` (TR-04) | Responsable de TR-04 | Proyecto listo para escribir pruebas |
| 3 | Levantar el backend con Docker y cargar `data.sql` | Equipo | Backend local reproducible (pasos en el README) |
| 4 | Implementar y ejecutar los escenarios de HU01 (`HU01-06`) | Guerel García | Clase de pruebas de HU01 |
| 4 | Implementar y ejecutar los escenarios de HU02 (`HU02-06`) | Juan Diego Bolaños | Clase de pruebas de HU02 |
| 4 | Sesión exploratoria de cada HU por un integrante distinto al autor | Equipo (revisión cruzada) | Hallazgos registrados como issues |
| 4 | Ejecución de la suite en la matriz de dispositivos | Equipo | Resultados por dispositivo |
| 4 | QA final, README de instalación y verificación del APK | Guerel García | README y APK verificado |
| 4 | Inventario de pruebas, reporte de defectos y release (TR-10) | Responsable de TR-10 | Artefactos de prueba y release |

---

## 5. Diseño de las pruebas

### 5.1 Entorno y datos de prueba

| Elemento | Definición |
| :--- | :--- |
| **Backend** | BackVynils en Docker (`docker compose up`), API en `http://10.0.2.2:3000/` desde el emulador. |
| **Datos** | Se cargan con `sql/data.sql` del repositorio BackVynils, que borra los datos y los deja en un estado conocido antes de cada ciclo de pruebas. |
| **Servidor simulado** | `MockWebServer` (OkHttp) dentro de las pruebas `androidTest`, para forzar carga lenta, errores y lista vacía. La URL base de la API se puede reemplazar desde la prueba. |
| **Sincronización** | Un `IdlingResource` que marca las peticiones en curso, para que Espresso espere a la red sin usar `Thread.sleep`. |
| **Ejecución** | Android Studio y la línea de comandos: `./gradlew connectedDebugAndroidTest`. |

**Datos conocidos que usan los escenarios** (de `data.sql`):

| Álbum (id) | Género · sello | Artista | Tracks |
| :--- | :--- | :--- | :--- |
| Buscando América (100) | Salsa · Elektra | Rubén Blades | Decisiones (5:05), Desapariciones (6:29) |
| Poeta del pueblo (101) | Salsa · Elektra | Rubén Blades | Ninguno |
| A Night at the Opera (102) | Rock · EMI | Queen | Ninguno |
| A Day at the Races (103) | Rock · EMI | Queen | Ninguno |

### 5.2 Matriz de dispositivos

El `minSdk` del proyecto es **API 24 (Android 7.0)**, decidido en la [planeación del Sprint 1](Acta-Semana-3#4-decisiones-y-acuerdos).

| Nivel | Dispositivo | Uso |
| :--- | :--- | :--- |
| API 24 (Android 7.0) | Emulador, pantalla pequeña | Versión mínima soportada: suite completa. |
| Una API intermedia (por ejemplo, API 30) | Emulador, pantalla estándar | Suite completa. |
| API más reciente disponible | Emulador, pantalla estándar | Suite completa. |
| Dispositivo físico (si hay) | Teléfono de un integrante | Instalación del APK y recorrido manual de las dos historias. |

### 5.3 Escenarios E2E planeados

Todos los escenarios se automatizan con Espresso. El tipo es **P** (positivo), **N** (negativo) o **M** (mixto: falla y luego se recupera). La **fuente de datos** indica si el escenario corre contra el backend real (**Real**) o contra el servidor simulado (**Mock**).

| ID | Historia | Escenario | Tipo | Datos |
| :--- | :---: | :--- | :---: | :---: |
| PE-TR-01 | — | El visitante elige su perfil y llega al catálogo. | P | Real |
| PE-HU01-01 | HU01 | El catálogo muestra los 4 álbumes del backend, la misma cantidad que devuelve `GET /albums`. | P | Real |
| PE-HU01-02 | HU01 | Cada tarjeta muestra portada, nombre, artista y año (por ejemplo, *Buscando América*, Rubén Blades, 1984). | P | Real |
| PE-HU01-03 | HU01 | Mientras la respuesta tarda, se ve el indicador de progreso y luego el catálogo. | P | Mock |
| PE-HU01-04 | HU01 | Ante un error 500 se muestra el mensaje de error y el botón de reintentar. | N | Mock |
| PE-HU01-05 | HU01 | Tras un error, tocar reintentar vuelve a pedir los datos y muestra el catálogo. | M | Mock |
| PE-HU01-06 | HU01 | Con una lista vacía se muestra el estado vacío. | N | Mock |
| PE-HU01-07 | HU01 | Tocar un álbum abre su detalle. | P | Real |
| PE-HU02-01 | HU02 | El detalle de *Buscando América* muestra portada, nombre, fecha (1 de agosto de 1984), género, sello y descripción. | P | Real |
| PE-HU02-02 | HU02 | El detalle lista los artistas del álbum (Rubén Blades). | P | Real |
| PE-HU02-03 | HU02 | El detalle lista los tracks con nombre y duración (*Decisiones* 5:05, *Desapariciones* 6:29). | P | Real |
| PE-HU02-04 | HU02 | Un álbum sin tracks (*Poeta del pueblo*) muestra el mensaje que lo indica. | N | Real |
| PE-HU02-05 | HU02 | Cerrar el detalle o presionar atrás regresa al catálogo en el mismo punto de la lista. | P | Real |
| PE-HU02-06 | HU02 | Ante un error al cargar el detalle se puede reintentar y se muestra el álbum. | M | Mock |
| PE-HU02-07 | HU02 | Un álbum inexistente (404) muestra un mensaje de error sin cerrar la aplicación. | N | Mock |

**Distribución:** 9 positivos (60 %), 4 negativos (27 %) y 2 mixtos (13 %), que se aproxima a la proporción 60/30/10 planteada en OBJ-01.

A estos escenarios automatizados se suman las **sesiones exploratorias manuales** (una por historia) con estas cartas:
- **HU01:** explorar el catálogo con listas largas, desplazamiento rápido, rotación de pantalla, pérdida de conexión durante la carga y reintento repetido.
- **HU02:** explorar el detalle con descripciones largas, álbumes con uno o varios artistas, álbumes con y sin tracks, y navegación de ida y vuelta desde distintos álbumes.

### 5.4 Trazabilidad con los criterios de aceptación

| Historia | Criterio de aceptación | Escenarios que lo cubren |
| :---: | :--- | :--- |
| HU01 | La lista muestra portada, nombre, artista y año. | PE-HU01-01, PE-HU01-02, PE-HU01-06 |
| HU01 | Hay indicador de progreso al cargar y, si falla, un mensaje con reintento. | PE-HU01-03, PE-HU01-04, PE-HU01-05 |
| HU01 | Al tocar un álbum se navega a su detalle. | PE-HU01-07 |
| HU02 | Se muestran portada, nombre, fecha, género, sello y descripción. | PE-HU02-01 |
| HU02 | Se listan los artistas y los tracks (nombre y duración). | PE-HU02-02, PE-HU02-03 |
| HU02 | Si el álbum no tiene tracks, se muestra un mensaje. | PE-HU02-04 |
| HU02 | (Complementarios) navegación de regreso y errores de carga. | PE-HU02-05, PE-HU02-06, PE-HU02-07 |

### 5.5 Criterios de entrada y salida

| | Criterios |
| :--- | :--- |
| **Entrada** | La historia está implementada en su rama `feature/HUxx-...`. El proyecto compila en local. El backend está arriba con `data.sql` cargado. Las dependencias de prueba están configuradas (TR-04). |
| **Para integrar un PR a `develop`** | Los escenarios de la historia pasan en local, para el autor y para el revisor. El PR describe qué escenarios cubre y referencia su issue. |
| **Salida (para el release)** | El 100 % de los escenarios pasa en la matriz de dispositivos o tiene su defecto registrado. No quedan defectos de severidad crítica o alta abiertos. El inventario de pruebas y el reporte de defectos están actualizados. El APK está en el repositorio. |

---

## 6. Gestión de defectos

Los defectos se reportan como **issues** del repositorio con el label `bug`, el de su historia (`HU01`, `HU02`) y el milestone Sprint 1. Se pueden consultar con este filtro: [issues con label `bug`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=label%3Abug).

**Formato del reporte**
- **Título:** `[BUG][HU01] Descripción corta del fallo`.
- **Pasos para reproducir**, numerados.
- **Resultado esperado** y **resultado obtenido**.
- **Entorno:** dispositivo o emulador, versión de Android, versión de la app o rama.
- **Evidencia:** captura de pantalla o video.
- **Escenario relacionado:** el ID del escenario que lo detectó (por ejemplo, PE-HU01-04), o "exploratoria".
- **Severidad:** según la tabla.

| Severidad | Descripción | Ejemplo |
| :--- | :--- | :--- |
| **Crítica** | La app se cierra o impide usar una historia completa. | Cierre inesperado al abrir el catálogo. |
| **Alta** | Una funcionalidad de la historia falla o muestra datos incorrectos. | El detalle muestra los tracks de otro álbum. |
| **Media** | Falla parcial con una alternativa razonable. | El reintento exige tocar dos veces. |
| **Baja** | Defecto visual o de texto sin impacto en la función. | Margen o ortografía incorrectos. |

Cuando un defecto se corrige, el PR lo cierra con `Closes #<n>` y el escenario se vuelve a ejecutar en la matriz.

---

## 7. Riesgos y supuestos

| Riesgo o supuesto | Mitigación |
| :--- | :--- |
| El enunciado indica que las pruebas del equipo docente se harán desde Android Lollipop (API 21), pero el equipo fijó `minSdk` 24. | La decisión quedó documentada en el [acta de la semana 3](Acta-Semana-3#4-decisiones-y-acuerdos). Se debe confirmar con el equipo docente si API 24 es aceptable. |
| La interfaz está en Jetpack Compose, que no se localiza con los selectores clásicos de Espresso. | Usar las APIs de pruebas de Compose junto con Espresso y definir `testTag` o `contentDescription` desde el diseño de cada pantalla. |
| La fecha de lanzamiento (`1984-08-01`) puede mostrarse un día antes por la zona horaria al convertirla. | Escenario PE-HU02-01 verifica explícitamente el día mostrado. |
| Las portadas son URLs externas que pueden fallar o tardar. | Las pruebas verifican que el espacio de la portada exista, no que la imagen se haya cargado. Se define una imagen de respaldo para el error. |
| Pruebas inestables (*flaky*) por la red o el emulador. | Sincronizar con `IdlingResource` en vez de esperas fijas y repetir en local antes de reportar un defecto. |
| Los datos del backend cambian entre ciclos. | Recargar `data.sql` antes de cada ciclo. En el Sprint 1 solo se leen datos, así que no hay escrituras que alteren el estado. |
| El servidor usa HTTP sin cifrar. | Permitir tráfico en claro solo hacia los hosts de desarrollo en la configuración de red de la app. |

---

## 8. Artefactos de prueba

| Artefacto | Dónde estará |
| :--- | :--- |
| Estrategia de pruebas | Esta página |
| Inventario de pruebas (casos con resultado por dispositivo) | Página de la wiki enlazada desde [Sprint 1](Sprint-1#artefactos-de-prueba) |
| Scripts y casos en Espresso | Carpeta `app/src/androidTest` del repositorio, una clase por historia |
| Reportes de defectos | [Issues con label `bug`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=label%3Abug) |
| Resultados de ejecución | Resumen en la sección de artefactos de [Sprint 1](Sprint-1#artefactos-de-prueba) |
