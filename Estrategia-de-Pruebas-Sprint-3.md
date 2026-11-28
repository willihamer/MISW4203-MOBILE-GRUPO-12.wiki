# 🧪 Estrategia de pruebas — Sprint 3

Estrategia de pruebas de la iteración 3 de **Vinilos móvil**, la entrega final. Cubre las **doce historias de usuario (HU01 a HU12)** y mantiene la base de los sprints anteriores: pruebas E2E manuales y automatizadas con **Espresso**, regresión en cada integración y análisis de desempeño. Este sprint suma las **pruebas de reconocimiento** (aleatorias y de exploración sistemática) y la **revisión de accesibilidad**. Forma parte de la sección [Sprint 3](Sprint-3#estrategia-de-pruebas).

| | |
| :--- | :--- |
| **Sprint** | Sprint 3 · lunes 16 al domingo 29 de noviembre de 2026 (semanas 7 y 8) |
| **Historias bajo prueba** | **Regresión:** HU01 a HU08. **Nuevas:** HU09 Comentar un álbum · HU10 Agregar artistas favoritos · HU11 Agregar álbum a coleccionista · HU12 Agregar músicos a una banda |
| **Herramientas** | Espresso con AndroidX Test y JUnit 4, MockWebServer, pruebas unitarias JVM, Android Monkey, Robo test de Firebase Test Lab, Accessibility Scanner, TalkBack, Android Lint y Android Studio Profiler |
| **Responsable de la estrategia** | Diego Buitrago |
| **Relacionado** | [Estrategia del Sprint 1](Estrategia-de-Pruebas-Sprint-1) · [Estrategia del Sprint 2](Estrategia-de-Pruebas-Sprint-2) · [Backlog](Backlog-de-Producto) · [Diseño por historia](Diseno-por-Historia) · [Diseño de arquitectura](Dise%C3%B1o-de-Arquitectura) · [Defectos reportados](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=label%3Abug) |

**Contenido:** [1. Aplicación bajo pruebas](#1-aplicación-bajo-pruebas) · [2. Contexto](#2-contexto-de-la-estrategia-de-pruebas) · [3. TNT](#3-tnt-técnicas-niveles-y-tipos-de-pruebas) · [4. Distribución de esfuerzo](#4-distribución-de-esfuerzo) · [5. Diseño de las pruebas E2E](#5-diseño-de-las-pruebas-e2e) · [6. Implementación con Espresso](#6-implementación-con-espresso) · [7. Pruebas de reconocimiento](#7-pruebas-de-reconocimiento) · [8. Revisión de accesibilidad](#8-revisión-de-accesibilidad) · [9. Análisis de desempeño](#9-análisis-de-desempeño) · [10. Defectos y resultados](#10-gestión-de-defectos-y-reporte-de-resultados) · [11. Riesgos](#11-riesgos-y-supuestos) · [12. Artefactos](#12-artefactos-de-prueba)

---

## 1. Aplicación bajo pruebas

### 1.1 Nombre y versión

Vinilos móvil (`co.edu.uniandes.vinilos`), aplicación Android nativa en Kotlin del grupo 12 (MISW4203). Se prueba la versión que se etiqueta como release del Sprint 3 sobre `main` ([TR-18](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/48)), a partir del [release v2.0.0](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/releases/tag/v2.0.0) del Sprint 2. Funciona desde **Android 5.0 Lollipop (API 21)** hasta API 37 (`targetSdk`). Durante el sprint las pruebas corren sobre `develop`, y antes del etiquetado sobre `release`.

### 1.2 Descripción

Vinilos es un catálogo de álbumes, artistas y coleccionistas que consume la API REST **BackVynils**. Sigue **MVVM** con **Repository** (por interfaz) y **Service Adapter**, con interfaz en **layouts XML y Fragments** y View Binding. El visitante consulta el catálogo; el coleccionista, además, crea álbumes, agrega tracks y comentarios, marca artistas favoritos, arma su colección y agrega músicos a las bandas.

### 1.3 Funcionalidades core

| HU | Historia | Rol | Puntos | Autor | Qué se valida |
| :---: | :--- | :--- | :---: | :--- | :--- |
| HU01 | Consultar catálogo de álbumes | Visitante | 5 | Juan Diego | Lista con portada, nombre, artista y año; búsqueda y filtro por género; carga, vacío y error con reintento. |
| HU02 | Consultar detalle de un álbum | Visitante | 5 | Guerel | Datos del álbum, artistas, tracks y mensaje sin tracks; regreso al catálogo. |
| HU03 | Consultar listado de artistas | Visitante | 3 | Hamer | Músicos y bandas combinados, con tipo, búsqueda y filtro. |
| HU04 | Consultar detalle de un artista | Visitante | 5 | Diego | Imagen, nombre, descripción, fecha, álbumes e integrantes de las bandas. |
| HU05 | Consultar listado de coleccionistas | Visitante | 3 | Guerel | Nombres y correos, búsqueda y navegación al detalle. |
| HU06 | Consultar detalle de un coleccionista | Visitante | 5 | Juan Diego | Nombre, teléfono, correo, artistas favoritos y álbumes de la colección. |
| HU07 | Crear un álbum | Coleccionista | 8 | Hamer | Formulario con seis campos obligatorios, listas cerradas, confirmación y álbum nuevo en el catálogo. |
| HU08 | Asociar tracks a un álbum | Coleccionista | 5 | Diego | Nombre y duración `mm:ss` obligatorios; el track aparece en el detalle. |
| HU09 | Comentar un álbum | Coleccionista | 5 | Guerel | Comentario y calificación de 1 a 5 obligatorios, a nombre del coleccionista activo; aparece en el detalle. |
| HU10 | Agregar artistas favoritos | Coleccionista | 3 | Juan Diego | Favorito desde el detalle de músico o banda, sin duplicados; aparece en el detalle del coleccionista. |
| HU11 | Agregar álbum a coleccionista | Coleccionista | 5 | Hamer | Precio mayor que cero y estado obligatorios, sin duplicados; el álbum aparece en la colección. |
| HU12 | Agregar músicos a una banda | Coleccionista | 3 | Diego | Lista sin los integrantes actuales, búsqueda y selección; los músicos aparecen entre los integrantes. |

**Fuera del alcance:** HU13 a HU15 y la herramienta Kraken.

### 1.4 Diagramas y modelos

La arquitectura bajo prueba (clases, paquetes y componentes) está en el [diseño de arquitectura](Dise%C3%B1o-de-Arquitectura). El modelo de GUI y los recorridos por historia, con las pantallas P01 a P12, están en [Diseño por historia](Diseno-por-Historia).

```mermaid
flowchart LR
    VIS["Visitante"] -->|"consulta álbumes, artistas<br/>y coleccionistas"| APP["Vinilos móvil<br/>(sistema bajo prueba)"]
    COL["Coleccionista"] -->|"crea álbumes, tracks y comentarios,<br/>favoritos, colección e integrantes"| APP
    QA["Equipo de pruebas"] -->|"Espresso, Monkey, Robo,<br/>Accessibility Scanner y Profiler"| APP
    APP -->|"GET y POST sobre /albums, /musicians,<br/>/bands y /collectors"| BACK["BackVynils<br/>(API REST existente)"]
    MOCK["MockWebServer<br/>(solo en pruebas)"] -. "errores, listas vacías<br/>y escrituras" .-> APP
```

---

## 2. Contexto de la estrategia de pruebas

### 2.1 Objetivos

**[OBJ-01]:** Tener implementados con Espresso, antes del domingo 29 de noviembre de 2026, los escenarios E2E de la [sección 5](#5-diseño-de-las-pruebas-e2e) para las **doce historias** (90 casos en el release v3.0.0), cada historia con sus propios escenarios.

**[OBJ-02]:** Cubrir el **100 % de los criterios de aceptación** de HU01 a HU12 con al menos un escenario automatizado, verificable en la [matriz de trazabilidad](#55-trazabilidad-con-los-criterios-de-aceptación).

**[OBJ-03]:** Ejecutar la **suite de regresión completa** en cada PR y antes del release, en **API 21 y API 37**, con el 100 % de los casos exitosos o con su defecto registrado como issue.

**[OBJ-04]:** Ejecutar **pruebas de reconocimiento aleatorias** (Monkey, 3 semillas distintas en un emulador y 3 en un teléfono físico) y una **exploración sistemática** (Robo test) sobre el APK candidato, sin cierres ni ANR, o con cada falla registrada como issue.

**[OBJ-05]:** Revisar la **accesibilidad** de las doce historias con Accessibility Scanner y TalkBack, y corregir o registrar como issue cada observación de área táctil, contraste, descripciones y escalado de texto.

**[OBJ-06]:** **Perfilar** las doce historias en al menos tres dispositivos físicos diferentes, según la [sección 9](#9-análisis-de-desempeño).

**[OBJ-07]:** Llegar al release con **0 defectos críticos o altos abiertos**.

### 2.2 Duración y fases

| Fase | Fechas | Enfoque | Entregables |
| :--- | :--- | :--- | :--- |
| **1. Desarrollo y pruebas por historia** | 16 al 22 de noviembre | Cada autor implementa su historia con sus pruebas Espresso y unitarias; regresión en cada PR; revisión de accesibilidad de HU01 a HU09. | Scripts de HU09 a HU12, inventarios por historia, informe de accesibilidad. |
| **2. Reconocimiento y desempeño** | 23 al 26 de noviembre | Monkey y Robo test sobre el APK candidato, accesibilidad de HU10 a HU12, perfilamiento de las doce historias. | Resultados de reconocimiento, accesibilidad y perfilamiento; defectos como issues. |
| **3. Regresión final y cierre** | 27 al 29 de noviembre | Suite completa en API 21 y API 37, verificación de aceptación con el APK, reejecución de defectos y release. | Reporte de resultados, APK y release etiquetado. |

**Jornada de trabajo.** Reunión semanal del equipo y sesión de cierre antes del release, de forma sincrónica; el resto del trabajo es asincrónico por Slack, con respuesta en máximo 12 horas en días hábiles ([acuerdos del equipo](Equipo-y-Acuerdos)). Las tareas de prueba son los issues `HUxx-06` del [tablero](https://github.com/users/willihamer/projects/5).

### 2.3 Recursos y presupuesto

| Rol | Quién | Responsabilidades |
| :--- | :--- | :--- |
| Autor de la historia | HU01, HU06 y HU10: Juan Diego · HU02, HU05 y HU09: Guerel · HU03, HU07 y HU11: Hamer · HU04, HU08 y HU12: Diego | Implementa y ejecuta los escenarios de su historia antes de abrir el PR; corre la suite completa. |
| Revisor del PR | Otro integrante | Corre la suite completa y aprueba antes del *Squash and merge*. |
| Accesibilidad | Guerel | Recorrido con Accessibility Scanner y TalkBack, y correcciones. |
| Perfilamiento | Juan Diego, con los dispositivos físicos del equipo | Mediciones con Android Studio Profiler en tres dispositivos físicos. |
| Responsable de la estrategia | Diego | Estrategia, inventario consolidado y trazabilidad. |

| Recurso | Uso |
| :--- | :--- |
| Emuladores Nexus 5 (API 21) y Medium Phone (API 37) | Suite automatizada y Accessibility Scanner; Monkey en el Medium Phone. |
| Teléfonos físicos: Huawei Y9 2019, Honor X5d y Moto g41 | Perfilamiento y casos manuales con el APK; Monkey en el Huawei Y9 2019. |
| Firebase Test Lab (plan gratuito) | Robo test de exploración sistemática. |
| Backend compartido de BackVynils (HTTPS) | Datos semilla para las pruebas de lectura. |

**Presupuesto:** 0 USD. Se usan equipos propios, emuladores, el plan gratuito de Firebase Test Lab y el backend compartido; no hay *outsourcing*.

---

## 3. TNT: técnicas, niveles y tipos de pruebas

La estrategia combina tres herramientas de prueba sobre la app instalada, cada una con un enfoque distinto:

| Herramienta | Enfoque | Quién define el recorrido | Sección |
| :--- | :--- | :--- | :---: |
| **Espresso** | E2E automatizada con guion: cada escenario sigue los pasos de un criterio de aceptación y verifica el resultado esperado. | El equipo, en una clase por historia | [6](#6-implementación-con-espresso) |
| **Android Monkey** | Reconocimiento **aleatorio**: miles de eventos al azar, sin conocer la pantalla. | La herramienta, con una semilla fija | [7.1](#71-aleatorias-android-monkey) |
| **Robo test de Firebase Test Lab** | Reconocimiento con **exploración sistemática**: un *crawler* lee la interfaz, prueba cada elemento y arma el grafo de pantallas. | La herramienta, a partir de la pantalla inicial | [7.2](#72-exploración-sistemática-robo-test) |

| Nivel | Tipo | Técnica | Descripción | Objetivo |
| :--- | :--- | :--- | :--- | :---: |
| **Sistema** | Funcional, caja negra | **E2E automatizada con Espresso contra el backend real** | Escenarios de lectura de HU01 a HU06 con datos semilla conocidos. | [OBJ-01], [OBJ-02] |
| **Sistema** | Funcional, caja negra | **E2E automatizada con Espresso contra MockWebServer** | Errores HTTP, listas vacías y **todas las escrituras** (HU07 a HU12), para no alterar los datos compartidos. | [OBJ-01], [OBJ-02] |
| **Unidad** | Funcional, caja blanca | **Pruebas unitarias JVM** | ViewModels, repositorios, mapeadores y Service Adapter con una API falsa y corrutinas de prueba. | [OBJ-03] |
| **Sistema** | Regresión | **Suite completa en cada PR** | Las 90 pruebas Espresso y las pruebas unitarias en cada integración y antes del release. | [OBJ-03] |
| **Sistema** | Compatibilidad | **Matriz de API** | Suite completa en API 21 y API 37. | [OBJ-03] |
| **Sistema** | Funcional, caja negra, **aleatoria** | **Reconocimiento aleatorio con Android Monkey** | Eventos aleatorios (toques, gestos, navegación) con semilla fija; el oráculo es implícito: sin cierres ni ANR. | [OBJ-04] |
| **Sistema** | Funcional, caja negra, **exploración sistemática** | **Robo test de Firebase Test Lab** | Un *crawler* recorre la interfaz de forma sistemática y reporta cierres, pantallas visitadas y capturas. | [OBJ-04] |
| **Sistema** | Funcional, caja negra | **E2E manuales y exploratorias** | Instalación del APK, pérdida de conexión, rotación y fidelidad con el prototipo. | [OBJ-02] |
| **Sistema** | No funcional, **accesibilidad** | **Accessibility Scanner y TalkBack** | Área táctil, contraste, descripciones, encabezados, foco en errores y escalado de texto. | [OBJ-05] |
| **Sistema** | No funcional, **desempeño** | **Perfilamiento en dispositivos físicos** | CPU, memoria, red, fluidez, arranque y ANR por historia. | [OBJ-06] |
| **Unidad** | Estático | **Android Lint** | Microoptimizaciones, recursos sin uso y APIs por versión. | [OBJ-06] |

---

## 4. Distribución de esfuerzo

| Técnica | Proporción |
| :--- | :---: |
| Automatización E2E de HU09 a HU12 y regresión | 35 % |
| Pruebas de reconocimiento (Monkey y Robo) | 15 % |
| Revisión de accesibilidad y correcciones | 15 % |
| Perfilamiento y análisis con Lint | 20 % |
| Casos manuales, gestión de defectos y reporte de resultados | 15 % |

| Semana | Actividad | Recurso asignado | Tiempo asignado |
| :--- | :--- | :--- | :---: |
| Semana 7 (16 al 22 nov.) | Historias HU09 a HU12 con sus pruebas, regresión por PR y accesibilidad de HU01 a HU09 | Autores de las historias, Guerel | 45 % |
| Semana 8 (23 al 26 nov.) | Monkey, Robo test, accesibilidad de HU10 a HU12 y perfilamiento | Todo el equipo, Juan Diego | 35 % |
| Semana 8 (27 al 29 nov.) | Regresión final en API 21 y API 37, aceptación con el APK y release | Todo el equipo, responsable de TR-18 | 20 % |

---

## 5. Diseño de las pruebas E2E

### 5.1 Entorno y datos

| Elemento | Definición |
| :--- | :--- |
| **Backend** | BackVynils compartido por HTTPS (`BuildConfig.BASE_URL`), o local con `-PVINILOS_BASE_URL=<url>`. |
| **Servidor simulado** | MockWebServer dentro de `androidTest`; `VinilosTestRule` recibe su URL y `TestVinilosApplication` crea un `AppContainer` nuevo por prueba. |
| **Escrituras** | HU07 a HU12 solo contra MockWebServer, que registra cada `POST` y simula la respuesta. |
| **Sincronización** | `NetworkIdlingResource` y `awaitView`; nunca `Thread.sleep`. |
| **Animaciones** | Desactivadas en el dispositivo de pruebas. |

Los datos semilla (álbumes, artistas y coleccionistas) son los de la [estrategia del Sprint 2](Estrategia-de-Pruebas-Sprint-2#51-entorno-y-datos-de-prueba).

### 5.2 Matriz de dispositivos

| Nivel de API | Dispositivo | Pruebas |
| :--- | :--- | :--- |
| API 21 (Android 5.0) | Emulador Nexus 5, 1080 × 1920 | Suite completa, Monkey y caso de instalación |
| API 37 (`targetSdk`) | Emulador Medium Phone, 1080 × 2400 | Suite completa en cada PR, Monkey y Accessibility Scanner |
| Virtuales de Firebase Test Lab | Los disponibles en el plan gratuito | Robo test |
| Tres teléfonos físicos | Huawei Y9 2019, Honor X5d y Moto g41 | Perfilamiento y casos manuales |

### 5.3 Inventario de escenarios automatizados

90 casos en 14 clases de `app/src/androidTest/java/co/edu/uniandes/vinilos/` en el release v3.0.0. Eran 86 en la primera regresión del 25 de noviembre; las correcciones de [#125](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/125) y [#136](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/136) agregaron cuatro. El detalle de cada escenario de HU01 a HU08 está en la [estrategia del Sprint 2](Estrategia-de-Pruebas-Sprint-2#54-escenarios-e2e-automatizados), y el de HU10 a HU12 en su página de pruebas.

| Historia | Clase | Casos | Datos | Detalle |
| :---: | :--- | :---: | :---: | :--- |
| Perfil | `ProfileSelectionTest` | 6 | Real | PE-TR-01 a PE-TR-03, y PE-TR-04 a PE-TR-06: doble toque en coleccionista, en visitante y en un álbum ([#136](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/136)) |
| HU01 | `HU01AlbumCatalogTest` y `AlbumErrorFlowTest` (catálogo) | 6 + 3 | Real y Mock | PE-HU01-01 a PE-HU01-11 |
| HU02 | `HU02AlbumDetailTest` y `AlbumErrorFlowTest` (detalle) | 6 + 2 | Real y Mock | PE-HU02-01 a PE-HU02-10 |
| HU03 | `HU03ArtistListTest` | 5 | Real | PE-HU03-01 a PE-HU03-05 |
| HU04 | `HU04ArtistDetailTest` | 4 | Real | PE-HU04-01 a PE-HU04-04 |
| HU05 | `HU05CollectorListTest` | 8 | Mock | [Pruebas de HU05](Pruebas-HU05) |
| HU06 | `HU06CollectorDetailTest` | 7 | Mock | [Sección 5.4](#54-escenarios-de-hu06-y-hu09) |
| HU07 | `HU07CreateAlbumTest` | 7 | Mock | PE-HU07-01 a PE-HU07-06, y PE-HU07-07: Listo en la descripción cierra el teclado sin agregar líneas ([#125](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/125)) |
| HU08 | `HU08AddTrackTest` | 7 | Mock | PE-HU08-01 a PE-HU08-06 |
| HU09 | `HU09AddCommentTest` | 7 | Mock | [Sección 5.4](#54-escenarios-de-hu06-y-hu09) |
| HU10 | `HU10AddFavoriteArtistTest` | 6 | Mock | [Pruebas de HU10](Pruebas-HU10) |
| HU11 | `HU11AddCollectorAlbumTest` | 8 | Mock | [Pruebas de HU11](Pruebas-HU11) |
| HU12 | `HU12AddBandMemberTest` | 8 | Mock | [Pruebas de HU12](Pruebas-HU12) |
| | **Total** | **90** | | |

### 5.4 Escenarios de HU06 y HU09

| ID | Historia | Escenario | Método |
| :--- | :---: | :--- | :--- |
| PE-HU06-01 | HU06 | El detalle muestra nombre, teléfono y correo del coleccionista. | `muestraNombreTelefonoYCorreo` |
| PE-HU06-02 | HU06 | El detalle lista sus artistas favoritos. | `listaLosArtistasFavoritos` |
| PE-HU06-03 | HU06 | El detalle lista los álbumes de su colección. | `listaLosAlbumesDeLaColeccion` |
| PE-HU06-04 | HU06 | Un coleccionista sin favoritos ni álbumes muestra los mensajes que lo indican. | `muestraMensajesCuandoNoHayFavoritosNiAlbumes` |
| PE-HU06-05 | HU06 | Tras un error del servidor, reintentar muestra el detalle. | `permiteReintentarDespuesDeUnError` |
| PE-HU06-06 | HU06 | Un coleccionista inexistente (404) muestra un mensaje sin cerrar la app. | `coleccionistaInexistenteMuestraMensaje` |
| PE-HU06-07 | HU06 | Volver regresa al listado de coleccionistas. | `volverRegresaAlListado` |
| PE-HU09-01 | HU09 | El visitante lee los comentarios, pero no ve la opción de publicar. | `visitantePuedeLeerPeroNoPublicar` |
| PE-HU09-02 | HU09 | Publicar sin comentario ni calificación muestra los errores y no envía la solicitud. | `exigeLosDosCamposSinEnviarSolicitud` |
| PE-HU09-03 | HU09 | Publicar registra el comentario con el coleccionista activo y actualiza el detalle. | `publicaConElColeccionistaActivoYActualizaElDetalle` |
| PE-HU09-04 | HU09 | Un error del servidor conserva el borrador y permite reintentar. | `conservaElBorradorAnteErrorYPermiteReintentar` |
| PE-HU09-05 | HU09 | Cancelar cierra el formulario sin publicar. | `cancelarNoPublica` |
| PE-HU09-06 | HU09 | Recrear la actividad conserva el borrador. | `recrearLaActividadConservaElBorrador` |
| PE-HU09-07 | HU09 | Un álbum sin comentarios muestra el estado vacío. | `albumSinComentariosMuestraEstadoVacio` |

### 5.5 Trazabilidad con los criterios de aceptación

| HU | Criterio de aceptación | Escenarios |
| :---: | :--- | :--- |
| HU01 | Lista con portada, nombre, artista y año; carga y error con reintento; navegación al detalle. | PE-HU01-01 a PE-HU01-07 |
| HU02 | Datos del álbum, artistas y tracks; mensaje si no hay tracks. | PE-HU02-01 a PE-HU02-04 |
| HU03 | Músicos y bandas con imagen, nombre y tipo; navegación al detalle. | PE-HU03-01, PE-HU03-02, PE-HU04-01 |
| HU04 | Imagen, nombre, descripción y fecha; álbumes con navegación; integrantes de las bandas. | PE-HU04-01, PE-HU04-02, PE-HU02-10 |
| HU05 | Lista de coleccionistas con su nombre; navegación al detalle. | PE-HU05-01, PE-HU05-04 |
| HU06 | Nombre, teléfono y correo; artistas favoritos y álbumes de la colección. | PE-HU06-01 a PE-HU06-04 |
| HU07 | Seis campos obligatorios, listas cerradas, errores junto al campo, confirmación y solo en modo coleccionista. | PE-HU07-01 a PE-HU07-04 |
| HU08 | Nombre y duración `mm:ss` obligatorios; el track aparece en el detalle; solo en modo coleccionista. | PE-HU08-01 a PE-HU08-04 |
| HU09 | Comentario y calificación obligatorios; a nombre del coleccionista activo; aparece en el detalle; solo en modo coleccionista. | PE-HU09-01 a PE-HU09-03 |
| HU10 | Favorito desde músicos y bandas; aparece en el detalle del coleccionista; sin duplicados; solo en modo coleccionista. | [PE-HU10-01 a PE-HU10-05](Pruebas-HU10) |
| HU11 | Precio y estado obligatorios, precio mayor que cero; aparece en la colección; sin duplicados; solo en modo coleccionista. | [PE-HU11-01 a PE-HU11-05](Pruebas-HU11) |
| HU12 | Lista para escoger desde la banda, sin sus integrantes; el músico aparece entre los integrantes; solo en modo coleccionista. | [PE-HU12-01, PE-HU12-02, PE-HU12-04, PE-HU12-05 y PE-HU12-08](Pruebas-HU12) |

### 5.6 Casos E2E manuales

Se mantienen los casos PM-01 a PM-11 de la [estrategia del Sprint 2](Estrategia-de-Pruebas-Sprint-2#55-casos-e2e-manuales) y se agregan los de las historias nuevas, contra un backend local para no alterar los datos compartidos:

| ID | Historia | Caso | Resultado esperado |
| :--- | :---: | :--- | :--- |
| PM-12 | HU09 | Como coleccionista, comentar un álbum con y sin calificación, y compararlo con P10. | Se ven los errores; al completar, el comentario aparece en el detalle. |
| PM-13 | HU10 | Marcar como favorito un músico y una banda, y abrir el detalle del coleccionista. | Ambos aparecen entre sus favoritos; repetir solo informa que ya lo son. |
| PM-14 | HU11 | Agregar un álbum a la colección con precio inválido y luego válido, y compararlo con P11. | Se ve el error; al corregir, el álbum aparece en la colección. |
| PM-15 | HU12 | Agregar dos músicos a una banda desde P12, buscando uno por nombre sin tildes. | La lista no incluye a los integrantes; al agregar, los dos aparecen en la banda. |
| PM-16 | HU09 a HU12 | Entrar como visitante y recorrer álbum, artista y coleccionista. | No aparecen las opciones de comentar, favorito, colección ni agregar músico. |

### 5.7 Criterios de entrada y salida

| Momento | Criterios |
| :--- | :--- |
| **Entrada** | Historia en su rama `feature/HUxx-...` desde `develop` actualizado, compila y su diseño está en [Diseño por historia](Diseno-por-Historia). |
| **Integración de un PR** | Pasan los escenarios de la historia y la suite completa; Lint sin errores; aprobación de un compañero y *Squash and merge*. |
| **Salida (release)** | Suite completa en API 21 y API 37 sin fallas o con su defecto registrado; reconocimiento, accesibilidad y perfilamiento ejecutados y reportados; 0 defectos críticos o altos abiertos; APK en el release. |

---

## 6. Implementación con Espresso

Se mantienen las convenciones de la [estrategia del Sprint 2](Estrategia-de-Pruebas-Sprint-2#6-implementación-con-espresso):
- una clase por historia;
- `VinilosTestRule`, más `RuleChain` con MockWebServer para las escrituras;
- selectores `withId` y `withText`;
- `awaitView` y `NetworkIdlingResource`, nunca `Thread.sleep`.

Para pantallas pequeñas y Android 5, las utilidades de `testutil` agregan:
- **`scrollToBottom()`**, que lleva un `ScrollView` hasta el final sin animación;
- **`showCompletely()`**, que muestra completo un elemento de una lista antes de verificarlo;
- **`awaitSingleView()`**, que espera a que termine la animación de una lista.

Las escrituras verifican también la solicitud que envía la app. Por ejemplo, HU12 comprueba que se envíe un `POST /bands/101/musicians/{id}` por cada músico escogido.

```powershell
# Suite completa en el dispositivo conectado
.\gradlew.bat testDebugUnitTest lintDebug connectedDebugAndroidTest
# Una sola historia
.\gradlew.bat connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.class=co.edu.uniandes.vinilos.HU12AddBandMemberTest"
```

---

## 7. Pruebas de reconocimiento

Las pruebas de reconocimiento recorren la app sin un guion escrito por una persona, para encontrar cierres y bloqueos que los escenarios E2E no anticipan. Su **oráculo es implícito**: la app no debe cerrarse, mostrar un ANR ni quedar en una pantalla sin salida.

### 7.1 Aleatorias: Android Monkey

| Elemento | Definición |
| :--- | :--- |
| **Herramienta** | `adb shell monkey`, incluido en el SDK de Android |
| **APK** | El candidato al release, instalado con el backend compartido |
| **Dispositivos** | Emulador Medium Phone (API 37) y teléfono físico Huawei Y9 2019 (Android 9, API 28). La imagen de API 21 solo existe para procesadores x86 y no arranca en el equipo con Apple Silicon que ejecuta Monkey. El Huawei aporta un nivel de API más antiguo y un dispositivo real. |
| **Ejecuciones** | 3 semillas por dispositivo, todas distintas: 12, 34 y 56 en el emulador; 78, 90 y 21 en el Huawei. 5.000 eventos cada una, con los datos de la app borrados antes de cada ejecución (`pm clear`) para que empiece en la bienvenida |
| **Comando** | `adb shell monkey -p co.edu.uniandes.vinilos -s 12 --throttle 100 --pct-touch 60 --pct-motion 25 --pct-trackball 0 --pct-nav 0 --pct-majornav 10 --pct-appswitch 5 --pct-syskeys 0 --ignore-security-exceptions -v -v 5000` |
| **Evidencia** | Salida de Monkey y `adb logcat -b crash` de cada ejecución |
| **Criterio de éxito** | Las 6 ejecuciones terminan sin `CRASH` ni `ANR`. Una falla se reproduce con la misma semilla y se registra como issue `bug`. |

La semilla hace que la ejecución sea repetible. Los porcentajes ajustan la mezcla de eventos a una app táctil:
- **60 % toques y 25 % deslizamientos.** Recorren las listas, los detalles y los formularios.
- **10 % atrás y 5 % cambio de app.** Prueban la navegación y la recreación de pantallas.
- **Sin trackball, D-pad ni teclas del sistema** (`--pct-trackball 0 --pct-nav 0 --pct-syskeys 0`). En la mezcla por defecto eran cerca de la mitad de los eventos y en un teléfono táctil casi no producen cambios visibles.

Con `--throttle 100` (100 ms entre eventos), cada ejecución de 5.000 eventos dura unos 10 minutos. Cuando un evento abre otra app, Monkey la bloquea y vuelve a abrir Vinilos.

### 7.2 Exploración sistemática: Robo test

A diferencia de Monkey, que toca posiciones al azar, Robo test analiza la estructura de cada pantalla, ejecuta las acciones posibles (tocar, escribir, desplazar, volver) y lleva la cuenta de lo que ya visitó para llegar a pantallas nuevas.

| Elemento | Definición |
| :--- | :--- |
| **Herramienta** | Robo test de Firebase Test Lab (codelab de la semana 5) |
| **Proyecto** | Proyecto de Firebase con Google Analytics, en el plan gratuito. Test Lab está en el menú lateral de la consola. |
| **APK** | `app-debug.apk` de `develop`, que apunta al backend desplegado en Cloud Run para que los dispositivos de Test Lab lo alcancen |
| **Dispositivos** | Pixel 3 con API 28 (el dispositivo por defecto de la consola) y un dispositivo con una versión reciente de Android |
| **Recorrido** | Empieza en la bienvenida y explora los modos visitante y coleccionista. Si no entra como coleccionista, se repite con una directiva de clic (`--robo-directives`) sobre esa opción. |
| **Ejecución** | Desde la consola: Test Lab → Android Robo → subir el APK. Desde la terminal: `gcloud firebase test android run --type robo --app app-debug.apk --device model=blueline,version=28 --timeout 300s` |
| **Evidencia** | Las 7 pestañas del reporte: problemas de la prueba, Robo (actividades, pantallas, acciones y grafo de rastreo), registros (logcat), capturas, video, rendimiento (CPU, memoria y red) y accesibilidad |
| **Criterio de éxito** | Sin cierres ni ANR; las historias del visitante y del coleccionista aparecen en el recorrido. Cada problema de la prueba o de accesibilidad se analiza y, si aplica, se registra como issue. |

Robo escribe texto al azar en los formularios, así que puede crear álbumes, tracks o comentarios en el backend compartido. Después de cada ejecución se revisan los datos y se restablecen con `sql/data.sql` si hace falta.

---

## 8. Revisión de accesibilidad

| Elemento | Definición |
| :--- | :--- |
| **Herramientas** | **Accessibility Scanner** (área táctil, contraste, descripciones, texto sin exponer y escalado) y **TalkBack** (orden de lectura, foco y anuncios) |
| **Configuración** | Emulador API 37 en vertical; Scanner con fuente al 100 % y TalkBack con fuente al 150 % |
| **Alcance** | Las pantallas de HU01 a HU12, en sus estados inicial, con errores y con datos |
| **Criterios** | Área táctil de al menos 48 × 48 dp; contraste de al menos 4,5:1 en texto normal; imágenes con descripción o marcadas como decorativas; títulos como encabezados; foco en el primer campo con error; textos que se leen completos al 150 % |
| **Evidencia** | Exportación de Scanner, capturas antes y después, y lectura de TalkBack |
| **Cada observación** | Se corrige en el PR de la historia o se registra como issue con label `accessibility` |

Los resultados de HU01 a HU12 están en [Accesibilidad del Sprint 3](Accesibilidad-Sprint-3). Las prácticas aplicadas en el código están en [Buenas prácticas del Sprint 3](Buenas-Practicas-Sprint-3#3-accesibilidad).

---

## 9. Análisis de desempeño

Se mantienen la herramienta, las métricas, el procedimiento y los umbrales de la [estrategia del Sprint 2](Estrategia-de-Pruebas-Sprint-2#7-análisis-de-desempeño):
- **Herramientas:** Android Studio Profiler, `dumpsys meminfo` y `dumpsys gfxinfo`.
- **Métricas:** CPU, memoria, fugas, red, fluidez, arranque en frío y ANR.
- **Procedimiento:** tres repeticiones por escenario con el mismo APK.
- **Umbrales:** sin ANR; arranque en frío menor a 5 s; menos del 50 % de fotogramas lentos; sin crecimiento sostenido de memoria.

Se aplica a las **doce historias**:

| Historia | Escenario que se perfila |
| :---: | :--- |
| — | Arranque en frío hasta la selección de perfil |
| HU01 | Abrir el catálogo, desplazarse con portadas, buscar y filtrar |
| HU02 | Abrir y cerrar el detalle de varios álbumes; rotar |
| HU03 | Abrir el listado de artistas, filtrar y buscar |
| HU04 | Abrir el detalle de un músico y de una banda con su imagen |
| HU05 | Abrir el listado de coleccionistas y buscar |
| HU06 | Abrir el detalle de un coleccionista con favoritos y álbumes |
| HU07 | Completar y guardar el formulario de álbum |
| HU08 | Agregar un track desde el detalle del álbum |
| HU09 | Publicar un comentario y verlo en el detalle |
| HU10 | Marcar un artista como favorito y abrir el detalle del coleccionista |
| HU11 | Agregar un álbum a la colección |
| HU12 | Abrir P12, buscar y agregar dos músicos a una banda |

Dispositivos: Huawei Y9 2019, Honor X5d y Moto g41 (físicos), más el emulador API 37 como referencia. Los resultados del Sprint 2 están en [Perfilamiento del Sprint 2](Perfilamiento-Sprint-2). Las prácticas de memoria y ANR que se miden están en [Buenas prácticas del Sprint 3](Buenas-Practicas-Sprint-3).

---

## 10. Gestión de defectos y reporte de resultados

Se mantiene el [formato de defectos](Estrategia-de-Pruebas-Sprint-2#81-reporte-de-defectos): issue con label `bug`, el label de la historia, el milestone del sprint, pasos, resultado esperado y obtenido, entorno, evidencia, origen y severidad. El origen puede ser un escenario E2E, "exploratoria", "regresión", "Monkey", "Robo", "accesibilidad" o "perfilamiento". Cada corrección cierra su issue con `Closes #<n>` y se reejecuta la suite.

Los resultados se reportan en conjunto: cada reporte corresponde a una ejecución de la suite completa sobre la misma versión, con el inventario por nivel de API y las evidencias de reconocimiento, accesibilidad y perfilamiento. Se enlazan en los [artefactos de prueba del Sprint 3](Sprint-3#artefactos-de-prueba).

---

## 11. Riesgos y supuestos

| Riesgo o supuesto | Mitigación |
| :--- | :--- |
| Las escrituras de HU07 a HU12 alteran los datos compartidos y rompen las pruebas de lectura. | Escrituras automatizadas solo con MockWebServer. Monkey, contra el backend compartido: con 5.000 eventos al azar no logra completar un formulario, así que no crea datos, y la cuenta de escrituras se revisa en su salida. Robo, que necesita el backend desplegado, con revisión de los datos después de cada ejecución y restablecimiento con `sql/data.sql` si hace falta. |
| En BackVynils un músico pertenece a una sola banda: agregarlo a otra lo saca de la anterior (HU12). | El repositorio descarta las bandas en caché tras agregar; las pruebas usan MockWebServer. |
| Monkey sale de la app o se queda en ajustes del sistema. | `--pct-syskeys 0`, `-p` con el paquete de la app y semillas fijas. |
| El plan gratuito de Firebase Test Lab limita las ejecuciones diarias y los dispositivos. | Una ejecución de Robo por versión candidata, en un dispositivo virtual. |
| El emulador de Android 5 muestra diálogos del sistema (por ejemplo, del *launcher*) que quitan el foco a la app. | Repetir la ejecución tras cerrar el diálogo y registrar solo las fallas que se reproducen. |
| Pruebas intermitentes por la red, las animaciones o pantallas pequeñas. | Animaciones desactivadas, utilidades de `testutil` y repetición antes de reportar. |

---

## 12. Artefactos de prueba

| Artefacto | Dónde está |
| :--- | :--- |
| Estrategia de pruebas | Esta página |
| Resultados de pruebas (Espresso y reconocimiento) | [Resultados de pruebas del Sprint 3](Resultados-de-Pruebas-Sprint-3) |
| Inventarios por historia | [HU05](Pruebas-HU05) · [HU10](Pruebas-HU10) · [HU11](Pruebas-HU11) · [HU12](Pruebas-HU12) · escenarios de HU01 a HU08 en la [estrategia del Sprint 2](Estrategia-de-Pruebas-Sprint-2#54-escenarios-e2e-automatizados) |
| Scripts en Espresso | [`app/src/androidTest/java/co/edu/uniandes/vinilos/`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/tree/develop/app/src/androidTest/java/co/edu/uniandes/vinilos) |
| Pruebas unitarias | [`app/src/test/java/co/edu/uniandes/vinilos/`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/tree/develop/app/src/test/java/co/edu/uniandes/vinilos) |
| Revisión de accesibilidad | [Accesibilidad del Sprint 3](Accesibilidad-Sprint-3) |
| Perfilamiento | [Perfilamiento del Sprint 2](Perfilamiento-Sprint-2) |
| Buenas prácticas y microoptimizaciones | [Buenas prácticas del Sprint 3](Buenas-Practicas-Sprint-3) · [Microoptimizaciones del Sprint 3](Microoptimizaciones-Sprint-3) |
| Reportes de defectos | [Issues con label `bug`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=label%3Abug) |
