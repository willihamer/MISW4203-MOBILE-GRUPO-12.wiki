# 📋 Backlog de producto

El alcance comprende las historias **HU01-HU12**. Las HU01-HU06 son del **visitante** y las HU07-HU12 del **coleccionista**. Las historias HU13-HU15 quedan fuera del alcance.

Restricción del curso: **5 HU acumuladas al final del Sprint 2** y **8 HU al final del Sprint 3**.

## Resumen y distribución por sprint

| ID | Historia de usuario | Rol | Puntos | Sprint | Responsable | Endpoints (BackVynils) |
| :---: | :--- | :--- | :---: | :---: | :--- | :--- |
| HU01 | Consultar catálogo de álbumes | Visitante | 5 | 1 | Juan Diego | `GET /albums` |
| HU02 | Consultar detalle de un álbum | Visitante | 5 | 1 | Guerel | `GET /albums/{id}` |
| HU03 | Consultar listado de artistas | Visitante | 3 | 2 | Hamer | `GET /musicians`, `GET /bands` |
| HU04 | Consultar detalle de un artista | Visitante | 5 | 2 | Diego | `GET /musicians/{id}`, `GET /bands/{id}` |
| HU05 | Consultar listado de coleccionistas | Visitante | 3 | 2 | Guerel | `GET /collectors` |
| HU06 | Consultar detalle de un coleccionista | Visitante | 5 | 2 | Juan Diego | `GET /collectors/{id}`, `GET /collectors/{id}/albums` |
| HU07 | Crear un álbum | Coleccionista | 8 | 2 | Hamer | `POST /albums` |
| HU08 | Asociar tracks a un álbum | Coleccionista | 5 | 2 | Diego | `POST /albums/{id}/tracks` |
| HU09 | Comentar un álbum | Coleccionista | 5 | 3 | Guerel | `POST /albums/{id}/comments` |
| HU10 | Agregar artistas favoritos | Coleccionista | 3 | 3 | Juan Diego | `POST /collectors/{id}/musicians/{id}`, `POST /collectors/{id}/bands/{id}` |
| HU11 | Agregar álbum a coleccionista | Coleccionista | 5 | 3 | Hamer | `POST /collectors/{id}/albums/{id}` |
| HU12 | Agregar músicos a una banda | Coleccionista | 3 | 3 | Diego | `POST /bands/{id}/musicians/{id}` |
| | **Total** | | **55** | | | |

**Por sprint:** Sprint 1 = 10 pts (+ arquitectura base) · Sprint 2 = 29 pts · Sprint 3 = 16 pts. HU03 y HU04 se entregaron en el release del Sprint 1; HU06 a HU08 se adelantaron al Sprint 2.

> La estimación se hizo en puntos de historia (escala Fibonacci). Las HU de escritura pesan más porque incluyen formularios, validaciones y manejo de errores del servidor: HU07 tiene el formulario más grande (8); HU08, HU09 y HU11 tienen formularios cortos (5); HU10 y HU12 son una acción sobre un artista ya existente (3).

---

## Diseño asociado a las historias

Cada HU tiene sus pantallas, componentes y recorrido en [Diseño por historia](Diseno-por-Historia).

## Historias de usuario

### HU01 - Consultar catálogo de álbumes

[Consultar pantallas y recorrido de HU01](Diseno-por-Historia#hu01)

**Como** visitante **quiero** navegar el catálogo de álbumes **para** escoger los que más me interesan.

Criterios de aceptación:
- Se muestra la lista de álbumes con portada, nombre, artista y año de lanzamiento.
- Mientras carga se ve un indicador de progreso; si la petición falla se muestra un mensaje y la opción de reintentar.
- Al tocar un álbum se navega a su detalle (HU02).

### HU02 - Consultar detalle de un álbum

[Consultar pantallas y recorrido de HU02](Diseno-por-Historia#hu02)

**Como** visitante **quiero** ver el detalle de un álbum **para** ampliar la información sobre él.

Criterios de aceptación:
- Se muestran portada, nombre, fecha de lanzamiento, género, sello discográfico y descripción.
- Se listan los artistas del álbum y sus tracks (nombre y duración).
- Si el álbum no tiene tracks, se muestra un mensaje indicándolo.

### HU03 - Consultar listado de artistas

[Consultar pantallas y recorrido de HU03](Diseno-por-Historia#hu03)

**Como** visitante **quiero** ver el listado de artistas **para** escoger los que más me interesan.

Criterios de aceptación:
- La lista incluye músicos y bandas, con imagen y nombre, y distingue el tipo de artista.
- Al tocar un artista se navega a su detalle (HU04).

> El backend no tiene un endpoint único de artistas: hay que combinar `GET /musicians` y `GET /bands`.

### HU04 - Consultar detalle de un artista

[Consultar pantallas y recorrido de HU04](Diseno-por-Historia#hu04)

**Como** visitante **quiero** ver el detalle de un artista **para** ampliar la información sobre él.

Criterios de aceptación:
- Se muestran imagen, nombre y descripción; fecha de nacimiento (músico) o de creación (banda).
- Se listan los álbumes del artista; al tocar uno se navega al detalle del álbum.
- Para bandas, se listan sus músicos.

### HU05 - Consultar listado de coleccionistas

[Consultar pantallas y recorrido de HU05](Diseno-por-Historia#hu05)

**Como** visitante **quiero** consultar el listado de coleccionistas **para** seleccionar el que más me interese.

Criterios de aceptación:
- Se muestra la lista de coleccionistas con su nombre.
- Al tocar un coleccionista se navega a su detalle (HU06).

### HU06 - Consultar detalle de un coleccionista

[Consultar pantallas y recorrido de HU06](Diseno-por-Historia#hu06)

**Como** visitante **quiero** ver el detalle de un coleccionista **para** conocer sus gustos musicales.

Criterios de aceptación:
- Se muestran nombre, teléfono y correo.
- Se listan sus artistas favoritos y los álbumes de su colección.

### HU07 - Crear un álbum

[Consultar pantallas y recorrido de HU07](Diseno-por-Historia#hu07)

**Como** coleccionista **quiero** agregar un álbum al listado **para** ampliar el catálogo.

Criterios de aceptación:
- El formulario pide nombre, URL de portada, fecha de lanzamiento, descripción, género y sello discográfico; todos son obligatorios.
- Género (Classical, Salsa, Rock, Folk) y sello (Sony Music, EMI, Discos Fuentes, Elektra, Fania Records) se eligen de una lista cerrada.
- Los errores de validación se muestran junto al campo; al guardar con éxito se confirma y el álbum aparece en el catálogo.
- La opción solo está disponible en modo coleccionista.

### HU08 - Asociar tracks a un álbum

[Consultar pantallas y recorrido de HU08](Diseno-por-Historia#hu08)

**Como** coleccionista **quiero** agregar tracks a un álbum **para** actualizar el catálogo.

Criterios de aceptación:
- Desde el detalle del álbum se abre un formulario con nombre y duración (formato `mm:ss`), ambos obligatorios.
- Al guardar con éxito, el track aparece en el detalle del álbum.
- La opción solo está disponible en modo coleccionista.

### HU09 - Comentar un álbum

[Consultar pantallas y recorrido de HU09](Diseno-por-Historia#hu09)

**Como** coleccionista **quiero** comentar un álbum **para** dar a conocer mi opinión.

Criterios de aceptación:
- Desde el detalle del álbum se abre un formulario con el comentario y una calificación de 1 a 5; ambos son obligatorios.
- El comentario se registra a nombre del coleccionista con el que se ingresó a la app.
- Al guardar con éxito, el comentario aparece en el detalle del álbum con su calificación.
- La opción solo está disponible en modo coleccionista.

### HU10 - Agregar artistas favoritos

[Consultar pantallas y recorrido de HU10](Diseno-por-Historia#hu10)

**Como** coleccionista **quiero** agregar mis artistas favoritos **para** que los demás usuarios conozcan mis gustos musicales.

Criterios de aceptación:
- Desde el detalle de un artista, el coleccionista puede marcarlo como favorito; funciona para músicos y para bandas.
- Al agregarlo con éxito, el artista aparece entre los favoritos del detalle del coleccionista (HU06).
- Si el artista ya es favorito, se indica y no se vuelve a agregar.
- La opción solo está disponible en modo coleccionista.

### HU11 - Agregar álbum a coleccionista

[Consultar pantallas y recorrido de HU11](Diseno-por-Historia#hu11)

**Como** coleccionista **quiero** agregar un álbum **para** poder venderlo o intercambiarlo.

Criterios de aceptación:
- Desde el detalle del álbum se abre un formulario con el precio y el estado (activo o inactivo); ambos son obligatorios y el precio debe ser un número mayor que cero.
- Al guardar con éxito, el álbum aparece en la colección del coleccionista (HU06).
- Si el álbum ya está en su colección, se informa y no se vuelve a agregar.
- La opción solo está disponible en modo coleccionista.

### HU12 - Agregar músicos a una banda

[Consultar pantallas y recorrido de HU12](Diseno-por-Historia#hu12)

**Como** coleccionista **quiero** agregar músicos a una banda **para** actualizar su información.

Criterios de aceptación:
- Desde el detalle de una banda se abre la lista de músicos para escoger uno.
- La lista no incluye a los músicos que ya pertenecen a la banda.
- Al agregarlo con éxito, el músico aparece entre los integrantes de la banda (HU04).
- La opción solo está disponible en modo coleccionista.

---

## Tareas por historia

Cada tarea es un **issue** en el tablero, con milestone, labels y responsable. Todas las tareas de una historia, incluida su tarea de diseño, se hacen en el sprint de esa HU.

> **Responsables:** cada historia de usuario (con sus 6 tareas) la implementa **una sola persona**. Las tareas de Inception ya tienen responsable. Las retrospectivas (TR-19, TR-20, TR-22) son de Diego y los releases (TR-10, TR-14, TR-18) de Juan Diego; las transversales del Sprint 1 (TR-01 a TR-06) también son de Juan Diego. En el Sprint 1, Juan Diego y Guerel intercambiaron HU01 y HU02.

### Tareas de Inception (Inception)

| ID | Tarea | Capa | Responsable |
| :--- | :--- | :--- | :--- |
| IN-01 | Prototipo navegable en Figma de las 8 HU: pantallas, componentes y transiciones | Diseño | Juan Diego |
| IN-02 | Configurar GitFlow: ramas `main`, `develop` y `release`, protección de ramas y solo *Squash and merge* | Configuración | Hamer |
| IN-03 | Wiki de Inception: secciones por sprint, backlog, tablero, prototipo y actas de las semanas 1 y 2 | Documentación | Guerel |
| IN-04 | Incorporar la retroalimentación de Uniandes (issues con label `feedback-uniandes`) y retrospectiva de Inception | Documentación | Diego |
| IN-05 | Gestión del backlog en GitHub: labels, milestones, tablero e issues | Documentación | Diego |

### Transversales (Sprint 1)

| ID | Tarea | Capa | Responsable |
| :--- | :--- | :--- | :--- |
| TR-01 | Crear el proyecto Android (Kotlin, Gradle, dependencias de Jetpack, red e imágenes) | Configuración | Juan Diego |
| TR-02 | Cliente HTTP y Service Adapter base con manejo de errores | Red | Juan Diego |
| TR-03 | Navegación: selección de perfil y bottom navigation (Navigation Component) | Vista | Juan Diego |
| TR-04 | Configurar Espresso y la estructura de pruebas | Pruebas | Juan Diego |
| TR-05 | README con setup, dependencias y generación del APK | Documentación | Juan Diego |
| TR-06 | Documento de arquitectura y estrategia de pruebas en la wiki | Documentación | Juan Diego |
| TR-19 | Retrospectiva del Sprint 1 y actualización de la wiki (entregables, actas de las semanas 3 y 4, retroalimentación) | Documentación | Diego |
| TR-10 | Release del Sprint 1, con README, arquitectura, estrategia de pruebas, reporte de defectos y APK | Pruebas | Juan Diego |

### HU01 - Catálogo de álbumes (Sprint 1)

| ID | Tarea | Capa | Responsable |
| :--- | :--- | :--- | :--- |
| HU01-01 | Diseño de la pantalla de catálogo | Diseño | Juan Diego |
| HU01-02 | Modelo `Album` y servicio `GET /albums` | Red | Juan Diego |
| HU01-03 | `AlbumRepository` con caché de la lista | Repositorio | Juan Diego |
| HU01-04 | `AlbumListViewModel` (estados cargando / éxito / error) | ViewModel | Juan Diego |
| HU01-05 | Fragment, layout y `RecyclerView` con carga de portadas | Vista | Juan Diego |
| HU01-06 | Pruebas E2E en Espresso e inventario | Pruebas | Juan Diego |

### HU02 - Detalle de álbum (Sprint 1)

| ID | Tarea | Capa | Responsable |
| :--- | :--- | :--- | :--- |
| HU02-01 | Diseño de la pantalla de detalle de álbum | Diseño | Guerel |
| HU02-02 | Servicio `GET /albums/{id}` y modelos `Track` / `Performer` | Red | Guerel |
| HU02-03 | Consulta por id en `AlbumRepository` | Repositorio | Guerel |
| HU02-04 | `AlbumDetailViewModel` | ViewModel | Guerel |
| HU02-05 | Fragment de detalle con listas de artistas y tracks | Vista | Guerel |
| HU02-06 | Pruebas E2E en Espresso e inventario | Pruebas | Guerel |

### Transversales (Sprint 2)

| ID | Tarea | Capa | Responsable |
| :--- | :--- | :--- | :--- |
| TR-20 | Retrospectiva del Sprint 2 y actualización de la wiki (entregables, actas de las semanas 5 y 6, retroalimentación) | Documentación | Diego |
| TR-14 | Release del Sprint 2, con README, arquitectura, estrategia de pruebas, reporte de defectos y APK | Pruebas | Juan Diego |

### HU03 - Listado de artistas (Sprint 2)

| ID | Tarea | Capa | Responsable |
| :--- | :--- | :--- | :--- |
| HU03-01 | Diseño de la pantalla de listado de artistas | Diseño | Hamer |
| HU03-02 | Modelos `Musician` / `Band` y servicios `GET /musicians`, `GET /bands` | Red | Hamer |
| HU03-03 | `ArtistRepository` que combina músicos y bandas, con caché | Repositorio | Hamer |
| HU03-04 | `ArtistListViewModel` | ViewModel | Hamer |
| HU03-05 | Fragment y `RecyclerView` de artistas | Vista | Hamer |
| HU03-06 | Pruebas E2E en Espresso e inventario | Pruebas | Hamer |

### HU04 - Detalle de artista (Sprint 2)

| ID | Tarea | Capa | Responsable |
| :--- | :--- | :--- | :--- |
| HU04-01 | Diseño de la pantalla de detalle de artista | Diseño | Diego |
| HU04-02 | Servicios `GET /musicians/{id}` y `GET /bands/{id}` | Red | Diego |
| HU04-03 | Consulta por id en `ArtistRepository` | Repositorio | Diego |
| HU04-04 | `ArtistDetailViewModel` | ViewModel | Diego |
| HU04-05 | Fragment de detalle (álbumes y, para bandas, músicos) | Vista | Diego |
| HU04-06 | Pruebas E2E en Espresso e inventario | Pruebas | Diego |

### HU05 - Listado de coleccionistas (Sprint 2)

| ID | Tarea | Capa | Responsable |
| :--- | :--- | :--- | :--- |
| HU05-01 | Diseño de la pantalla de listado de coleccionistas | Diseño | Guerel |
| HU05-02 | Modelo `Collector` y servicio `GET /collectors` | Red | Guerel |
| HU05-03 | `CollectorRepository` con caché | Repositorio | Guerel |
| HU05-04 | `CollectorListViewModel` | ViewModel | Guerel |
| HU05-05 | Fragment y `RecyclerView` de coleccionistas | Vista | Guerel |
| HU05-06 | Pruebas E2E en Espresso e inventario | Pruebas | Guerel |

### HU06 - Detalle de coleccionista (Sprint 2)

| ID | Tarea | Capa | Responsable |
| :--- | :--- | :--- | :--- |
| HU06-01 | Diseño de la pantalla de detalle de coleccionista | Diseño | Juan Diego |
| HU06-02 | Servicios `GET /collectors/{id}` y `GET /collectors/{id}/albums` | Red | Juan Diego |
| HU06-03 | Consulta por id en `CollectorRepository` | Repositorio | Juan Diego |
| HU06-04 | `CollectorDetailViewModel` | ViewModel | Juan Diego |
| HU06-05 | Fragment de detalle (artistas favoritos y álbumes) | Vista | Juan Diego |
| HU06-06 | Pruebas E2E en Espresso e inventario | Pruebas | Juan Diego |

### HU07 - Crear álbum (Sprint 2)

| ID | Tarea | Capa | Responsable |
| :--- | :--- | :--- | :--- |
| HU07-01 | Diseño del formulario de creación de álbum | Diseño | Hamer |
| HU07-02 | Servicio `POST /albums` | Red | Hamer |
| HU07-03 | Creación en `AlbumRepository` e invalidación de la caché del catálogo | Repositorio | Hamer |
| HU07-04 | `CreateAlbumViewModel` con validaciones de campos | ViewModel | Hamer |
| HU07-05 | Fragment del formulario (selector de fecha y listas de género y sello) | Vista | Hamer |
| HU07-06 | Pruebas E2E en Espresso e inventario | Pruebas | Hamer |

### HU08 - Asociar tracks (Sprint 2)

| ID | Tarea | Capa | Responsable |
| :--- | :--- | :--- | :--- |
| HU08-01 | Diseño del formulario de nuevo track | Diseño | Diego |
| HU08-02 | Servicio `POST /albums/{id}/tracks` | Red | Diego |
| HU08-03 | Creación de track en el repositorio y actualización del detalle | Repositorio | Diego |
| HU08-04 | `AddTrackViewModel` con validación de duración | ViewModel | Diego |
| HU08-05 | Fragment del formulario de track | Vista | Diego |
| HU08-06 | Pruebas E2E en Espresso e inventario | Pruebas | Diego |

### Transversales (Sprint 3)

| ID | Tarea | Capa | Responsable |
| :--- | :--- | :--- | :--- |
| TR-22 | Retrospectiva del Sprint 3 y cierre de la wiki (entregables, actas de las semanas 7 y 8, retroalimentación) | Documentación | Diego |
| TR-18 | Release del Sprint 3, con README, arquitectura, estrategia de pruebas, reporte de defectos y APK | Pruebas | Juan Diego |

### HU09 - Comentar un álbum (Sprint 3)

| ID | Tarea | Capa | Responsable |
| :--- | :--- | :--- | :--- |
| HU09-01 | Diseño del formulario de comentario y de la lista de comentarios del álbum | Diseño | Guerel |
| HU09-02 | Modelo `Comment` y servicio `POST /albums/{id}/comments` | Red | Guerel |
| HU09-03 | Creación de comentario en `AlbumRepository` y actualización del detalle | Repositorio | Guerel |
| HU09-04 | `AddCommentViewModel` con validación de comentario y calificación | ViewModel | Guerel |
| HU09-05 | Formulario de comentario desde el detalle del álbum y lista de comentarios | Vista | Guerel |
| HU09-06 | Pruebas E2E en Espresso e inventario | Pruebas | Guerel |

### HU10 - Agregar artistas favoritos (Sprint 3)

| ID | Tarea | Capa | Responsable |
| :--- | :--- | :--- | :--- |
| HU10-01 | Diseño de la acción para marcar un artista como favorito | Diseño | Juan Diego |
| HU10-02 | Servicios `POST /collectors/{id}/musicians/{id}` y `POST /collectors/{id}/bands/{id}` | Red | Juan Diego |
| HU10-03 | Agregar favorito en `CollectorRepository` y actualizar el detalle del coleccionista | Repositorio | Juan Diego |
| HU10-04 | Estado de favorito en el ViewModel del detalle de artista | ViewModel | Juan Diego |
| HU10-05 | Botón de favorito en el detalle de artista | Vista | Juan Diego |
| HU10-06 | Pruebas E2E en Espresso e inventario | Pruebas | Juan Diego |

### HU11 - Agregar álbum a coleccionista (Sprint 3)

| ID | Tarea | Capa | Responsable |
| :--- | :--- | :--- | :--- |
| HU11-01 | Diseño del formulario para agregar un álbum a la colección | Diseño | Hamer |
| HU11-02 | Servicio `POST /collectors/{id}/albums/{id}` | Red | Hamer |
| HU11-03 | Agregar álbum en `CollectorRepository` y actualizar la colección | Repositorio | Hamer |
| HU11-04 | `AddCollectorAlbumViewModel` con validación de precio y estado | ViewModel | Hamer |
| HU11-05 | Formulario de precio y estado desde el detalle del álbum | Vista | Hamer |
| HU11-06 | Pruebas E2E en Espresso e inventario | Pruebas | Hamer |

### HU12 - Agregar músicos a una banda (Sprint 3)

| ID | Tarea | Capa | Responsable |
| :--- | :--- | :--- | :--- |
| HU12-01 | Diseño del selector de músicos de una banda | Diseño | Diego |
| HU12-02 | Servicio `POST /bands/{id}/musicians/{id}` | Red | Diego |
| HU12-03 | Agregar integrante en `ArtistRepository` y actualizar el detalle de la banda | Repositorio | Diego |
| HU12-04 | `AddBandMemberViewModel` con los músicos disponibles | ViewModel | Diego |
| HU12-05 | Selector de músicos desde el detalle de la banda | Vista | Diego |
| HU12-06 | Pruebas E2E en Espresso e inventario | Pruebas | Diego |
