# 📋 Backlog de producto

El MVP comprende las historias **HU01–HU08**. Las HU01–HU06 son del **visitante** y las HU07–HU08 del **coleccionista**. Las historias HU09–HU15 quedan fuera del alcance.

Restricción del curso: **5 HU acumuladas al final del Sprint 2** y **8 HU al final del Sprint 3**.

## Resumen y distribución por sprint

| ID | Historia de usuario | Rol | Puntos | Sprint | Endpoints (BackVynils) |
| :---: | :--- | :--- | :---: | :---: | :--- |
| HU01 | Consultar catálogo de álbumes | Visitante | 5 | 1 | `GET /albums` |
| HU02 | Consultar detalle de un álbum | Visitante | 5 | 1 | `GET /albums/{id}` |
| HU03 | Consultar listado de artistas | Visitante | 3 | 2 | `GET /musicians`, `GET /bands` |
| HU04 | Consultar detalle de un artista | Visitante | 5 | 2 | `GET /musicians/{id}`, `GET /bands/{id}` |
| HU05 | Consultar listado de coleccionistas | Visitante | 3 | 2 | `GET /collectors` |
| HU06 | Consultar detalle de un coleccionista | Visitante | 5 | 3 | `GET /collectors/{id}`, `GET /collectors/{id}/albums` |
| HU07 | Crear un álbum | Coleccionista | 8 | 3 | `POST /albums` |
| HU08 | Asociar tracks a un álbum | Coleccionista | 5 | 3 | `POST /albums/{id}/tracks` |
| | **Total** | | **39** | | |

**Por sprint:** Sprint 1 = 10 pts (+ arquitectura base) · Sprint 2 = 11 pts · Sprint 3 = 18 pts.

> La estimación se hizo en puntos de historia (escala Fibonacci). Las HU de escritura (HU07, HU08) pesan más porque incluyen formularios, validaciones y manejo de errores del servidor.

---

## Historias de usuario

### HU01 — Consultar catálogo de álbumes
**Como** visitante **quiero** navegar el catálogo de álbumes **para** escoger los que más me interesan.

Criterios de aceptación:
- Se muestra la lista de álbumes con portada, nombre, artista y año de lanzamiento.
- Mientras carga se ve un indicador de progreso; si la petición falla se muestra un mensaje y la opción de reintentar.
- Al tocar un álbum se navega a su detalle (HU02).

### HU02 — Consultar detalle de un álbum
**Como** visitante **quiero** ver el detalle de un álbum **para** ampliar la información sobre él.

Criterios de aceptación:
- Se muestran portada, nombre, fecha de lanzamiento, género, sello discográfico y descripción.
- Se listan los artistas del álbum y sus tracks (nombre y duración).
- Si el álbum no tiene tracks, se muestra un mensaje indicándolo.

### HU03 — Consultar listado de artistas
**Como** visitante **quiero** ver el listado de artistas **para** escoger los que más me interesan.

Criterios de aceptación:
- La lista incluye músicos y bandas, con imagen y nombre, y distingue el tipo de artista.
- Al tocar un artista se navega a su detalle (HU04).

> El backend no tiene un endpoint único de artistas: hay que combinar `GET /musicians` y `GET /bands`.

### HU04 — Consultar detalle de un artista
**Como** visitante **quiero** ver el detalle de un artista **para** ampliar la información sobre él.

Criterios de aceptación:
- Se muestran imagen, nombre y descripción; fecha de nacimiento (músico) o de creación (banda).
- Se listan los álbumes del artista; al tocar uno se navega al detalle del álbum.
- Para bandas, se listan sus músicos.

### HU05 — Consultar listado de coleccionistas
**Como** visitante **quiero** consultar el listado de coleccionistas **para** seleccionar el que más me interese.

Criterios de aceptación:
- Se muestra la lista de coleccionistas con su nombre.
- Al tocar un coleccionista se navega a su detalle (HU06).

### HU06 — Consultar detalle de un coleccionista
**Como** visitante **quiero** ver el detalle de un coleccionista **para** conocer sus gustos musicales.

Criterios de aceptación:
- Se muestran nombre, teléfono y correo.
- Se listan sus artistas favoritos y los álbumes de su colección.

### HU07 — Crear un álbum
**Como** coleccionista **quiero** agregar un álbum al listado **para** ampliar el catálogo.

Criterios de aceptación:
- El formulario pide nombre, URL de portada, fecha de lanzamiento, descripción, género y sello discográfico; todos son obligatorios.
- Género (Classical, Salsa, Rock, Folk) y sello (Sony Music, EMI, Discos Fuentes, Elektra, Fania Records) se eligen de una lista cerrada.
- Los errores de validación se muestran junto al campo; al guardar con éxito se confirma y el álbum aparece en el catálogo.
- La opción solo está disponible en modo coleccionista.

### HU08 — Asociar tracks a un álbum
**Como** coleccionista **quiero** agregar tracks a un álbum **para** actualizar el catálogo.

Criterios de aceptación:
- Desde el detalle del álbum se abre un formulario con nombre y duración (formato `mm:ss`), ambos obligatorios.
- Al guardar con éxito, el track aparece en el detalle del álbum.
- La opción solo está disponible en modo coleccionista.

---

## Tareas por historia

Cada tarea es un **issue** en el tablero, con milestone, labels y responsable. Las tareas de diseño se hacen en Inception; las demás, en el sprint de su HU.

> **Responsables:** se asignan en la reunión del lunes buscando que la suma de puntos por persona quede equilibrada en cada sprint.

### Transversales (Sprint 1)

| ID | Tarea | Capa | Responsable |
| :--- | :--- | :--- | :--- |
| TR-01 | Crear el proyecto Android (Kotlin, Gradle, dependencias de Jetpack, red e imágenes) | Configuración | `<por asignar>` |
| TR-02 | Cliente HTTP y Service Adapter base con manejo de errores | Red | `<por asignar>` |
| TR-03 | Navegación: selección de perfil y bottom navigation (Navigation Component) | Vista | `<por asignar>` |
| TR-04 | Configurar Espresso y la estructura de pruebas | Pruebas | `<por asignar>` |
| TR-05 | README con setup, dependencias y generación del APK | Documentación | `<por asignar>` |
| TR-06 | Documento de arquitectura y estrategia de pruebas en la wiki | Documentación | `<por asignar>` |

### HU01 — Catálogo de álbumes (Sprint 1)

| ID | Tarea | Capa | Responsable |
| :--- | :--- | :--- | :--- |
| HU01-01 | Diseño de la pantalla de catálogo | Diseño | Juan Diego |
| HU01-02 | Modelo `Album` y servicio `GET /albums` | Red | `<por asignar>` |
| HU01-03 | `AlbumRepository` con caché de la lista | Repositorio | `<por asignar>` |
| HU01-04 | `AlbumListViewModel` (estados cargando / éxito / error) | ViewModel | `<por asignar>` |
| HU01-05 | Fragment, layout y `RecyclerView` con carga de portadas | Vista | `<por asignar>` |
| HU01-06 | Pruebas E2E en Espresso e inventario | Pruebas | `<por asignar>` |

### HU02 — Detalle de álbum (Sprint 1)

| ID | Tarea | Capa | Responsable |
| :--- | :--- | :--- | :--- |
| HU02-01 | Diseño de la pantalla de detalle de álbum | Diseño | Juan Diego |
| HU02-02 | Servicio `GET /albums/{id}` y modelos `Track` / `Performer` | Red | `<por asignar>` |
| HU02-03 | Consulta por id en `AlbumRepository` | Repositorio | `<por asignar>` |
| HU02-04 | `AlbumDetailViewModel` | ViewModel | `<por asignar>` |
| HU02-05 | Fragment de detalle con listas de artistas y tracks | Vista | `<por asignar>` |
| HU02-06 | Pruebas E2E en Espresso e inventario | Pruebas | `<por asignar>` |

### HU03 — Listado de artistas (Sprint 2)

| ID | Tarea | Capa | Responsable |
| :--- | :--- | :--- | :--- |
| HU03-01 | Diseño de la pantalla de listado de artistas | Diseño | Juan Diego |
| HU03-02 | Modelos `Musician` / `Band` y servicios `GET /musicians`, `GET /bands` | Red | `<por asignar>` |
| HU03-03 | `ArtistRepository` que combina músicos y bandas, con caché | Repositorio | `<por asignar>` |
| HU03-04 | `ArtistListViewModel` | ViewModel | `<por asignar>` |
| HU03-05 | Fragment y `RecyclerView` de artistas | Vista | `<por asignar>` |
| HU03-06 | Pruebas E2E en Espresso e inventario | Pruebas | `<por asignar>` |

### HU04 — Detalle de artista (Sprint 2)

| ID | Tarea | Capa | Responsable |
| :--- | :--- | :--- | :--- |
| HU04-01 | Diseño de la pantalla de detalle de artista | Diseño | Juan Diego |
| HU04-02 | Servicios `GET /musicians/{id}` y `GET /bands/{id}` | Red | `<por asignar>` |
| HU04-03 | Consulta por id en `ArtistRepository` | Repositorio | `<por asignar>` |
| HU04-04 | `ArtistDetailViewModel` | ViewModel | `<por asignar>` |
| HU04-05 | Fragment de detalle (álbumes y, para bandas, músicos) | Vista | `<por asignar>` |
| HU04-06 | Pruebas E2E en Espresso e inventario | Pruebas | `<por asignar>` |

### HU05 — Listado de coleccionistas (Sprint 2)

| ID | Tarea | Capa | Responsable |
| :--- | :--- | :--- | :--- |
| HU05-01 | Diseño de la pantalla de listado de coleccionistas | Diseño | Juan Diego |
| HU05-02 | Modelo `Collector` y servicio `GET /collectors` | Red | `<por asignar>` |
| HU05-03 | `CollectorRepository` con caché | Repositorio | `<por asignar>` |
| HU05-04 | `CollectorListViewModel` | ViewModel | `<por asignar>` |
| HU05-05 | Fragment y `RecyclerView` de coleccionistas | Vista | `<por asignar>` |
| HU05-06 | Pruebas E2E en Espresso e inventario | Pruebas | `<por asignar>` |

### HU06 — Detalle de coleccionista (Sprint 3)

| ID | Tarea | Capa | Responsable |
| :--- | :--- | :--- | :--- |
| HU06-01 | Diseño de la pantalla de detalle de coleccionista | Diseño | Juan Diego |
| HU06-02 | Servicios `GET /collectors/{id}` y `GET /collectors/{id}/albums` | Red | `<por asignar>` |
| HU06-03 | Consulta por id en `CollectorRepository` | Repositorio | `<por asignar>` |
| HU06-04 | `CollectorDetailViewModel` | ViewModel | `<por asignar>` |
| HU06-05 | Fragment de detalle (artistas favoritos y álbumes) | Vista | `<por asignar>` |
| HU06-06 | Pruebas E2E en Espresso e inventario | Pruebas | `<por asignar>` |

### HU07 — Crear álbum (Sprint 3)

| ID | Tarea | Capa | Responsable |
| :--- | :--- | :--- | :--- |
| HU07-01 | Diseño del formulario de creación de álbum | Diseño | Juan Diego |
| HU07-02 | Servicio `POST /albums` | Red | `<por asignar>` |
| HU07-03 | Creación en `AlbumRepository` e invalidación de la caché del catálogo | Repositorio | `<por asignar>` |
| HU07-04 | `CreateAlbumViewModel` con validaciones de campos | ViewModel | `<por asignar>` |
| HU07-05 | Fragment del formulario (selector de fecha y listas de género y sello) | Vista | `<por asignar>` |
| HU07-06 | Pruebas E2E en Espresso e inventario | Pruebas | `<por asignar>` |

### HU08 — Asociar tracks (Sprint 3)

| ID | Tarea | Capa | Responsable |
| :--- | :--- | :--- | :--- |
| HU08-01 | Diseño del formulario de nuevo track | Diseño | Juan Diego |
| HU08-02 | Servicio `POST /albums/{id}/tracks` | Red | `<por asignar>` |
| HU08-03 | Creación de track en el repositorio y actualización del detalle | Repositorio | `<por asignar>` |
| HU08-04 | `AddTrackViewModel` con validación de duración | ViewModel | `<por asignar>` |
| HU08-05 | Fragment del formulario de track | Vista | `<por asignar>` |
| HU08-06 | Pruebas E2E en Espresso e inventario | Pruebas | `<por asignar>` |
