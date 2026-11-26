# Diseño por historia de usuario

Esta página relaciona las doce historias del proyecto con sus pantallas y recorridos en Figma. Los criterios de aceptación, puntos y tareas se mantienen en el [backlog de producto](Backlog-de-Producto); los componentes y transiciones completos están en [Prototipo UX/UI](Prototipo-UX-UI).

Las capturas muestran el estado inicial de cada pantalla. Las pantallas largas se consultan mediante desplazamiento en Figma. El prototipo representa la interacción prevista; la implementación y sus pruebas corresponden a los sprints de desarrollo.

El MVP planeado en Inception tenía ocho historias. Al completarlo antes de lo previsto, el equipo agregó HU09 a HU12 para el Sprint 3, con sus pantallas P10, P11 y P12.

| Historia | Sprint | Puntos | Diseño |
| :--- | :---: | :---: | :--- |
| HU01 - Consultar catálogo de álbumes | 1 | 5 | [Pantallas y recorrido](#hu01) |
| HU02 - Consultar detalle de un álbum | 1 | 5 | [Pantallas y recorrido](#hu02) |
| HU03 - Consultar listado de artistas | 2 | 3 | [Pantallas y recorrido](#hu03) |
| HU04 - Consultar detalle de un artista | 2 | 5 | [Pantallas y recorrido](#hu04) |
| HU05 - Consultar listado de coleccionistas | 2 | 3 | [Pantallas y recorrido](#hu05) |
| HU06 - Consultar detalle de un coleccionista | 2 | 5 | [Pantallas y recorrido](#hu06) |
| HU07 - Crear un álbum | 2 | 8 | [Pantallas y recorrido](#hu07) |
| HU08 - Asociar tracks a un álbum | 2 | 5 | [Pantallas y recorrido](#hu08) |
| HU09 - Comentar un álbum | 3 | 5 | [Pantallas y recorrido](#hu09) |
| HU10 - Agregar artistas favoritos | 3 | 3 | [Pantallas y recorrido](#hu10) |
| HU11 - Agregar álbum a coleccionista | 3 | 5 | [Pantallas y recorrido](#hu11) |
| HU12 - Agregar músicos a una banda | 3 | 3 | [Pantallas y recorrido](#hu12) |

<a id="hu01"></a>

## HU01 Consultar catálogo de álbumes

**Recorrido previsto:** P01 → P02: entrar como visitante y consultar el catálogo de álbumes.

**Componentes:** Portadas, nombres, artistas, año, navegación inferior y estados de carga, vacío y error.

[Abrir flujo en Figma](https://www.figma.com/proto/catkjQFyU8dTXPvyGDPYbF/Vinilos-APP?page-id=0%3A1&node-id=1-2&starting-point-node-id=1%3A2) · [Ver criterios y tareas](Backlog-de-Producto)

<img src="images/prototipo/P02-catalogo-visitante.png" width="260" alt="HU01: P02-catalogo-visitante">

<img src="images/prototipo/P02-estado-cargando.png" width="260" alt="HU01: P02-estado-cargando">

<img src="images/prototipo/P02-estado-vacio.png" width="260" alt="HU01: P02-estado-vacio">

<img src="images/prototipo/P02-estado-error.png" width="260" alt="HU01: P02-estado-error">


<a id="hu02"></a>

## HU02 Consultar detalle de un álbum

**Recorrido previsto:** P02 → P03: seleccionar un álbum; cerrar el detalle para regresar al origen.

**Componentes:** Portada, información del álbum, artistas y tracks; controles de cierre y acceso al artista.

[Abrir flujo en Figma](https://www.figma.com/proto/catkjQFyU8dTXPvyGDPYbF/Vinilos-APP?page-id=0%3A1&node-id=1-2&starting-point-node-id=1%3A2) · [Ver criterios y tareas](Backlog-de-Producto)

<img src="images/prototipo/P03-detalle-album-visitante.png" width="260" alt="HU02: P03-detalle-album-visitante">


<a id="hu03"></a>

## HU03 Consultar listado de artistas

**Recorrido previsto:** Desde la navegación inferior, abrir P04; seleccionar un músico o una banda.

**Componentes:** Listado de artistas, imágenes, nombres y distinción entre músicos y bandas.

[Abrir flujo en Figma](https://www.figma.com/proto/catkjQFyU8dTXPvyGDPYbF/Vinilos-APP?page-id=0%3A1&node-id=1-2&starting-point-node-id=1%3A2) · [Ver criterios y tareas](Backlog-de-Producto)

<img src="images/prototipo/P04-artistas.png" width="260" alt="HU03: P04-artistas">


<a id="hu04"></a>

## HU04 Consultar detalle de un artista

**Recorrido previsto:** P04 → P05 o P05b: abrir el detalle de un músico o una banda; consultar sus álbumes.

**Componentes:** Datos del artista, álbumes asociados y, para bandas, integrantes.

[Abrir flujo en Figma](https://www.figma.com/proto/catkjQFyU8dTXPvyGDPYbF/Vinilos-APP?page-id=0%3A1&node-id=1-2&starting-point-node-id=1%3A2) · [Ver criterios y tareas](Backlog-de-Producto)

<img src="images/prototipo/P05-detalle-musico.png" width="260" alt="HU04: P05-detalle-musico">

<img src="images/prototipo/P05b-detalle-banda.png" width="260" alt="HU04: P05b-detalle-banda">


<a id="hu05"></a>

## HU05 Consultar listado de coleccionistas

**Recorrido previsto:** Desde la navegación inferior, abrir P06; seleccionar un coleccionista.

**Componentes:** Listado con iniciales, nombre y correo; búsqueda por nombre; estados de carga, vacío, sin coincidencias y error con reintento. Al seleccionar un coleccionista se navega a su detalle y se conserva la búsqueda al regresar.

[Abrir flujo en Figma](https://www.figma.com/proto/catkjQFyU8dTXPvyGDPYbF/Vinilos-APP?page-id=0%3A1&node-id=1-2&starting-point-node-id=1%3A2) · [Ver criterios y tareas](Backlog-de-Producto)

<img src="images/prototipo/P06-coleccionistas.png" width="260" alt="HU05: P06-coleccionistas">


<a id="hu06"></a>

## HU06 Consultar detalle de un coleccionista

**Recorrido previsto:** P06 → P07: abrir un coleccionista y consultar su información y colección.

**Componentes:** Nombre, información de contacto, artistas favoritos y álbumes de la colección.

[Abrir flujo en Figma](https://www.figma.com/proto/catkjQFyU8dTXPvyGDPYbF/Vinilos-APP?page-id=0%3A1&node-id=1-2&starting-point-node-id=1%3A2) · [Ver criterios y tareas](Backlog-de-Producto)

<img src="images/prototipo/P07-detalle-coleccionista.png" width="260" alt="HU06: P07-detalle-coleccionista">


<a id="hu07"></a>

## HU07 Crear un álbum

**Recorrido previsto:** Entrar como coleccionista → P02c → P08: abrir Crear álbum y recorrer el formulario y sus acciones.

**Componentes:** Nombre, URL de portada, fecha, descripción, género y sello; validación y acciones de guardar y cancelar.

[Abrir flujo en Figma](https://www.figma.com/proto/catkjQFyU8dTXPvyGDPYbF/Vinilos-APP?page-id=0%3A1&node-id=1-228&starting-point-node-id=1%3A228) · [Ver criterios y tareas](Backlog-de-Producto)

<img src="images/prototipo/P08-crear-album.png" width="260" alt="HU07: P08-crear-album">


<a id="hu08"></a>

## HU08 Asociar tracks a un álbum

**Recorrido previsto:** P02c → P03c → P09: abrir un álbum, seleccionar Agregar track y recorrer el formulario.

**Componentes:** Nombre y duración mm:ss, acciones de agregar, cancelar y cerrar.

[Abrir flujo en Figma](https://www.figma.com/proto/catkjQFyU8dTXPvyGDPYbF/Vinilos-APP?page-id=0%3A1&node-id=1-228&starting-point-node-id=1%3A228) · [Ver criterios y tareas](Backlog-de-Producto)

<img src="images/prototipo/P09-agregar-track.png" width="260" alt="HU08: P09-agregar-track">


<a id="hu09"></a>

## HU09 Comentar un álbum

**Recorrido previsto:** P02c → P03c → P10: abrir el detalle de un álbum en modo coleccionista, seleccionar Comentar, calificar de 1 a 5 y escribir la reseña; el comentario aparece en el detalle del álbum.

**Componentes:** Calificación con estrellas, reseña, validación de campos obligatorios, lista de comentarios del álbum con su estado vacío y acciones de publicar, cancelar y cerrar.

[Abrir flujo en Figma](https://www.figma.com/proto/catkjQFyU8dTXPvyGDPYbF/Vinilos-APP?page-id=0%3A1&node-id=1-228&starting-point-node-id=1%3A228) · [Ver criterios y tareas](Backlog-de-Producto#hu09---comentar-un-%C3%A1lbum)

<img src="images/prototipo/P10-comentar-album.png" width="260" alt="HU09: P10-comentar-album">


<a id="hu10"></a>

## HU10 Agregar artistas favoritos

**Recorrido previsto:** P04 → P05 o P05b: en modo coleccionista, abrir el detalle de un músico o una banda y tocar el corazón junto al nombre para agregarlo a los favoritos; el artista aparece luego en P07, en el detalle del coleccionista.

**Componentes:** Botón de favorito activo (relleno) o inactivo (contorno), oculto en modo visitante; mensaje de confirmación, aviso si el artista ya es favorito y mensaje de error que permite reintentar.

[Abrir flujo en Figma](https://www.figma.com/proto/catkjQFyU8dTXPvyGDPYbF/Vinilos-APP?page-id=0%3A1&node-id=1-228&starting-point-node-id=1%3A228) · [Ver criterios y tareas](Backlog-de-Producto#hu10---agregar-artistas-favoritos)

<img src="images/prototipo/P05-detalle-musico.png" width="260" alt="HU10: P05-detalle-musico">

<img src="images/prototipo/P05b-detalle-banda.png" width="260" alt="HU10: P05b-detalle-banda">


<a id="hu11"></a>

## HU11 Agregar álbum a coleccionista

**Recorrido previsto:** P02c → P03c → P11: abrir el detalle de un álbum en modo coleccionista, seleccionar Mi colección y registrar el precio y el estado.

**Componentes:** Precio (COP), selector de estado Activo / Inactivo, validación de campos obligatorios, aviso si el álbum ya está en la colección y acciones de agregar, cancelar y cerrar.

[Abrir flujo en Figma](https://www.figma.com/proto/catkjQFyU8dTXPvyGDPYbF/Vinilos-APP?page-id=0%3A1&node-id=1-228&starting-point-node-id=1%3A228) · [Ver criterios y tareas](Backlog-de-Producto#hu11---agregar-%C3%A1lbum-a-coleccionista)

<img src="images/prototipo/P11-agregar-a-mi-coleccion.png" width="260" alt="HU11: P11-agregar-a-mi-coleccion">


<a id="hu12"></a>

## HU12 Agregar músicos a una banda

**Recorrido previsto:** P04 → P05b → P12: en modo coleccionista, abrir el detalle de una banda, tocar Agregar músico en la sección de integrantes, buscar y escoger uno o varios músicos; los músicos aparecen luego entre los integrantes de la banda.

**Componentes:** Nombre de la banda, búsqueda de músicos, lista con foto e indicador de selección que excluye a los integrantes actuales, estados vacío, sin resultados y error con reintento, y acciones de cancelar, cerrar y agregar a la banda.

[Abrir flujo en Figma](https://www.figma.com/proto/catkjQFyU8dTXPvyGDPYbF/Vinilos-APP?page-id=0%3A1&node-id=1-228&starting-point-node-id=1%3A228) · [Ver criterios y tareas](Backlog-de-Producto#hu12---agregar-m%C3%BAsicos-a-una-banda)

<img src="images/prototipo/P05b-detalle-banda.png" width="260" alt="HU12: P05b-detalle-banda">

<img src="images/prototipo/P12-agregar-musico-banda.png" width="260" alt="HU12: P12-agregar-musico-banda">
