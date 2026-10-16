# 🎨 Prototipo UX/UI

| | |
| :--- | :--- |
| **Prototipo navegable** | [Flujo visitante](https://www.figma.com/proto/catkjQFyU8dTXPvyGDPYbF/Vinilos-APP?page-id=0%3A1&node-id=1-2&starting-point-node-id=1%3A2) · [Flujo coleccionista](https://www.figma.com/proto/catkjQFyU8dTXPvyGDPYbF/Vinilos-APP?page-id=0%3A1&node-id=1-228&starting-point-node-id=1%3A228) |
| **Archivo de diseño** | [Vinilos APP en Figma](https://www.figma.com/design/catkjQFyU8dTXPvyGDPYbF/Vinilos-APP?node-id=0-1) |
| **Responsable** | Juan Diego Bolaños |
| **Herramientas** | Google Stitch (generación de pantallas) + Figma (ajustes, overlays y transiciones) |
| **Sistema de diseño** | *Vinilos Liquid Dark*: estructura de Material Design 3 con estilo glassmorphism, solo modo oscuro |
| **Tamaño de frame** | 390 × 844 en Figma, con scroll vertical en las pantallas largas |

---

## Decisiones de UX

- **Selección de perfil.** El backend no maneja autenticación, pero las HU distinguen dos roles: **visitante** (HU01–HU06) y **coleccionista** (HU07 en adelante). La app abre con una pantalla de bienvenida para escoger perfil. Si se entra como coleccionista, el usuario escoge **quién es** de la lista de coleccionistas, porque desde HU09 (comentar, favoritos, mi colección) la app necesita saber qué coleccionista hace la acción.
- **Mismas pantallas, más acciones.** Ambos perfiles navegan igual. El coleccionista ve además los botones de escritura: crear álbum, agregar track, comentar, etc.
- **El detalle del álbum se ve como un modal** (bottom sheet sobre la pantalla de origen, con *handle* y botón cerrar). Se abre igual desde el catálogo, un artista o un coleccionista, y al cerrarlo el usuario sigue donde estaba. En el prototipo se abre como pantalla (*Navigate* con *Move in* hacia arriba) para que su contenido largo haga scroll; la X y el *handle* regresan con *Back*. Artista y coleccionista son pantallas completas para no apilar modales.
- **Los formularios cortos son bottom sheets** (track, comentario, colección, músico, premio). Solo *Crear álbum* es pantalla completa porque tiene seis campos.
- **Botones de formularios:** lado a lado, 50 % cada uno, **Cancelar** (vidrio) a la izquierda y la acción principal (gradiente) a la derecha. Nunca apilados.
- **Solo datos de la API.** El mockup no muestra campos que BackVynils no devuelve (formato del LP, RPM, calificaciones de álbum, país del artista, roles de integrantes…), para que el equipo no tenga que inventarlos al implementar.

---

## Sistema visual

| Elemento | Valor |
| :--- | :--- |
| Fondo | Medianoche `#0A0A14` con orbes de gradiente difuminados |
| Colores de acento | Violeta `#7C3AED` · Cian `#22D3EE` · Magenta `#EC4899` · Ámbar `#F59E0B` (poco uso) |
| Superficies | Vidrio esmerilado: blanco al 8–16 %, *blur* ~24 px, borde blanco al 15–20 % |
| Texto | `#F5F5FA` principal, `#C4C4D4` secundario (nunca gris oscuro sobre vidrio) |
| Estados | Éxito `#34D399` · Error `#F87171` |
| Tipografía | Sora (títulos) · Inter (cuerpo) |
| Radios | Tarjetas 24 dp · sheets 32 dp · botones y chips en píldora |
| Botón primario | Píldora con gradiente violeta → cian y brillo exterior |
| Motivo | Disco de vinilo asomando detrás de cada portada |
| Íconos | Material Symbols Rounded |

---

## Inventario de pantallas

Las **HU01–HU08** son el MVP. Las pantallas de **HU09–HU15** se diseñaron para tener el flujo completo, pero están fuera del alcance (ver [Backlog de producto](Backlog-de-Producto)).

| ID | Pantalla | HU | Tipo | Datos (según la API) | Acciones |
| :---: | :--- | :---: | :--- | :--- | :--- |
| P01 | Bienvenida | — | Pantalla | — | Explorar como visitante · Entrar como coleccionista |
| P01b | ¿Quién eres? | — | Sheet | Nombre y correo de cada coleccionista | Escoger coleccionista · Continuar |
| P02 / P02c | Catálogo de álbumes | HU01 | Pantalla | Portada, nombre, artista, año, género | Buscar · Filtrar por género · Abrir detalle · Crear álbum *(col.)* |
| P03 / P03c | Detalle de álbum | HU02 | **Modal** | Portada, nombre, fecha, género, sello, descripción, artista, tracks (nombre y duración), comentarios | Abrir artista · Agregar track, Mi colección y Comentar *(col.)* |
| P04 | Artistas | HU03 | Pantalla | Foto, nombre, tipo (músico / banda) | Filtrar Todos / Músicos / Bandas · Abrir detalle · Premios *(col.)* |
| P05 | Detalle de músico | HU04 · HU10 | Pantalla | Foto, nombre, fecha de nacimiento, descripción, álbumes, premios | Favorito · Asignar premio · Agregar álbum *(col.)* |
| P05b | Detalle de banda | HU04 · HU10 | Pantalla | Foto, nombre, fecha de creación, descripción, integrantes, álbumes, premios | Lo de P05 + Agregar músico *(col.)* |
| P06 | Coleccionistas | HU05 | Pantalla | Nombre y correo | Buscar · Abrir detalle |
| P07 | Detalle de coleccionista | HU06 | Pantalla | Nombre, teléfono, correo, artistas favoritos, colección (precio y estado), comentarios | Abrir álbum · Abrir artista |
| P08 | Crear álbum | HU07 | Pantalla | Nombre, URL de portada, fecha, descripción, género, sello (todos obligatorios) | Cancelar · Guardar álbum |
| P09 | Agregar track | HU08 | Sheet | Nombre, duración `mm:ss` (obligatorios) | Cancelar · Agregar track |
| P10 | Comentar álbum | HU09 | Sheet | Calificación (1–5) y comentario | Cancelar · Publicar comentario |
| P11 | Agregar a mi colección | HU11 | Sheet | Precio (COP) y estado Activo / Inactivo (obligatorios) | Cancelar · Agregar a mi colección |
| P12 | Agregar músico a la banda | HU12 | Sheet | Lista de músicos con selección | Cancelar · Agregar a la banda |
| P13 | Asociar álbum al artista | HU15 | Sheet | Lista de álbumes (portada, nombre, año) | Cancelar · Asociar álbum |
| P14 | Premios | HU13 | Pantalla | Nombre, organización y descripción de cada premio | Crear premio |
| P15 | Crear premio | HU13 | Sheet | Nombre, organización, descripción (obligatorios) | Cancelar · Crear premio |
| P16 | Asignar premio | HU14 | Sheet | Premio y fecha de premiación (obligatorios) | Cancelar · Asignar premio |

*(col.)* = solo en modo coleccionista. La versión con sufijo **c** (P02c, P03c) es la del coleccionista.

**Estados:** cada listado y detalle tiene variantes de **cargando** (esqueleto con brillo), **contenido**, **vacío** y **error** con botón *Reintentar*. En el prototipo se muestran sobre el catálogo (P02).

**Retroalimentación:** toasts de éxito ("Álbum creado", "Track agregado") y de error ("No se pudo guardar", con acción *Reintentar*), encima de la barra inferior.

**Valores cerrados de la API** (desplegables de P08):
- Género: Classical, Salsa, Rock, Folk.
- Sello discográfico: Sony Music, EMI, Discos Fuentes, Elektra, Fania Records.

---

## Componentes

| Componente | Dónde se usa | Variantes |
| :--- | :--- | :--- |
| Encabezado | P02, P04, P06 | Título + subtítulo · chip de perfil (Visitante / iniciales del coleccionista) |
| Barra de navegación inferior | P02, P04, P06 | Flotante de vidrio · Álbumes, Artistas, Coleccionistas · pestaña activa con píldora de gradiente |
| Campo de búsqueda | P02, P04, P06, P12, P13 | — |
| Chips | P02, P03, P04, P05 | Género · tipo de artista · año / sello |
| Tarjeta de álbum | P02, P05, P07 | Grilla · carrusel · con precio y estado (P07) |
| Fila de artista | P04 | Músico · Banda |
| Tarjeta de coleccionista | P01b, P06 | Avatar con iniciales en gradiente |
| Fila de track | P03 | Número, nombre, duración |
| Tarjeta de comentario | P03, P07 | Avatar, estrellas, texto |
| Tarjeta de premio | P05, P14 | Trofeo, nombre, organización, fecha o descripción |
| Botón de favorito | P05, P05b | Activo (relleno) · inactivo (contorno) |
| FAB | P02c, P14 | Solo coleccionista |
| Bottom sheet | P01b, P03, P09–P13, P15, P16 | *Handle*, título, botón cerrar |
| Campo de texto / desplegable / fecha | Formularios | Normal · con error ("Este campo es obligatorio") |
| Toast | Formularios | Éxito · error con *Reintentar* |
| Estado vacío / error | Listados y detalles | Ilustración + mensaje + botón |

---

## Transiciones

```mermaid
flowchart LR
    P01[P01 Bienvenida] -->|Explorar como visitante| P02
    P01 -->|Entrar como coleccionista| P01b([P01b ¿Quién eres?])
    P01b -->|Continuar| P02c
    subgraph Pestañas
      P02[P02 Álbumes · visitante]
      P02c[P02c Álbumes · coleccionista]
      P04[P04 Artistas]
      P06[P06 Coleccionistas]
    end
    P02 -->|toca álbum| P03[P03 Detalle de álbum]
    P02c -->|toca álbum| P03c[P03c Detalle de álbum]
    P02c -.->|FAB| P08[P08 Crear álbum]
    P03 -->|toca artista| P05[P05 Detalle de músico]
    P03c -->|toca artista| P05
    P03c -.-> P09([P09 Agregar track])
    P03c -.-> P10([P10 Comentar])
    P03c -.-> P11([P11 Mi colección])
    P04 -->|toca músico| P05
    P04 -->|toca banda| P05b[P05b Detalle de banda]
    P04 -->|Premios| P14[P14 Premios]
    P14 -.->|FAB| P15([P15 Crear premio])
    P05 -->|toca álbum| P03c
    P05b -->|toca álbum| P03c
    P05b -->|toca integrante| P05
    P05 -.-> P13([P13 Asociar álbum])
    P05 -.-> P16([P16 Asignar premio])
    P05b -.-> P12([P12 Agregar músico])
    P05b -.-> P13
    P05b -.-> P16
    P06 -->|toca coleccionista| P07[P07 Detalle de coleccionista]
    P07 -->|toca álbum| P03c
    P07 -->|toca artista| P05
    P07 -->|toca banda| P05b
```

Los nodos redondeados son bottom sheets (*Open overlay*) y las flechas punteadas son acciones exclusivas del coleccionista. No se dibujan los regresos (*Back* y *Close overlay*).

| Desde | Elemento | Hacia | Acción y animación en Figma |
| :--- | :--- | :--- | :--- |
| P01 | Explorar como visitante | P02 | Navigate · Dissolve 300 ms |
| P01 | Entrar como coleccionista | P01b | Open overlay · Move in ↑ 300 ms |
| P01b | Continuar | P02c | Navigate · Dissolve 300 ms |
| P01b | X | P01 | Close overlay |
| P02, P02c y estados de P02 | Pestañas Artistas / Coleccionistas | P04 / P06 | Navigate · Instantánea |
| P04 / P06 | Pestañas Álbumes / Artistas / Coleccionistas | P02c / P04 / P06 | Navigate · Instantánea |
| P02 | Tarjeta de álbum | P03 | Navigate · Move in ↑ 300 ms |
| P02c, P05, P05b, P07 | Tarjeta de álbum | P03c | Navigate · Move in ↑ 300 ms |
| P03 / P03c | X o *handle* | Pantalla de origen | Back |
| P03 / P03c | Chip del artista | P05 | Navigate · Push ← 300 ms |
| P03c | Agregar track · Mi colección · Comentar | P09 · P11 · P10 | Open overlay · Move in ↑ 300 ms |
| P02c | FAB "Crear álbum" | P08 | Navigate · Move in ↑ 300 ms |
| P08 | Flecha atrás · Cancelar · Guardar álbum | P02c | Back |
| P04 | Fila de músico (Rubén Blades, Willie Colón, Celia Cruz) | P05 | Navigate · Push ← 300 ms |
| P04 | Fila de banda (Queen, Fania All-Stars) | P05b | Navigate · Push ← 300 ms |
| P04 | Botón Premios (trofeo) | P14 | Navigate · Push ← 300 ms |
| P14 | FAB "Crear premio" | P15 | Open overlay · Move in ↑ 300 ms |
| P05 | Asignar premio · Agregar álbum | P16 · P13 | Open overlay · Move in ↑ 300 ms |
| P05b | Agregar músico · Asignar premio · Agregar álbum | P12 · P16 · P13 | Open overlay · Move in ↑ 300 ms |
| P05b | Tarjeta de integrante | P05 | Navigate · Push ← 300 ms |
| P06 | Tarjeta de coleccionista | P07 | Navigate · Push ← 300 ms |
| P07 | Artista favorito | P05 (Rubén Blades, Celia Cruz) · P05b (Queen) | Navigate · Push ← 300 ms |
| P09–P13, P15, P16 | X · Cancelar · acción principal | Pantalla de abajo | Close overlay |
| P05, P05b, P07, P08, P14 | Flecha atrás | Pantalla anterior | Back |
| P02 (chip "Visitante") y chip de perfil del coleccionista (P02c, P04–P08, P14) | Cambiar perfil | P01 | Navigate · Dissolve 300 ms |

En Figma hay dos *flow starting points*: **[Flujo visitante](https://www.figma.com/proto/catkjQFyU8dTXPvyGDPYbF/Vinilos-APP?page-id=0%3A1&node-id=1-2&starting-point-node-id=1%3A2)**, que empieza en P01, y **[Flujo coleccionista](https://www.figma.com/proto/catkjQFyU8dTXPvyGDPYbF/Vinilos-APP?page-id=0%3A1&node-id=1-228&starting-point-node-id=1%3A228)**, que empieza en P02c porque Figma no permite dos flujos en el mismo frame. Desde P01 también se llega al flujo coleccionista con *Entrar como coleccionista* → P01b → *Continuar*.

Los frames de los sheets miden lo mismo que la pantalla y ya traen el fondo atenuado, así que los overlays no necesitan posición *Bottom* ni fondo oscurecido adicional.
---

## Pantallas

Capturas exportadas de Figma (versión actual del prototipo). Cada imagen muestra lo que se ve al abrir la pantalla; en las pantallas largas el resto aparece haciendo scroll en el prototipo. Las pantallas se generaron con Google Stitch y se ajustaron en Figma (ver [Ajustes en Figma](#ajustes-en-figma)).

### Entrada y álbumes (HU01, HU02)

| P01 Bienvenida | P01b ¿Quién eres? | P02 Catálogo (visitante) | P02c Catálogo (coleccionista) |
| :---: | :---: | :---: | :---: |
| <img src="images/prototipo/P01-bienvenida.png" width="200" alt="P01 Bienvenida"> | <img src="images/prototipo/P01b-quien-eres.png" width="200" alt="P01b ¿Quién eres?"> | <img src="images/prototipo/P02-catalogo-visitante.png" width="200" alt="P02 Catálogo visitante"> | <img src="images/prototipo/P02c-catalogo-coleccionista.png" width="200" alt="P02c Catálogo coleccionista"> |

| P03 Detalle de álbum (visitante) | P03c Detalle de álbum (coleccionista) |
| :---: | :---: |
| <img src="images/prototipo/P03-detalle-album-visitante.png" width="200" alt="P03 Detalle de álbum visitante"> | <img src="images/prototipo/P03c-detalle-album-coleccionista.png" width="200" alt="P03c Detalle de álbum coleccionista"> |

### Artistas (HU03, HU04, HU10)

| P04 Artistas | P05 Detalle de músico | P05b Detalle de banda |
| :---: | :---: | :---: |
| <img src="images/prototipo/P04-artistas.png" width="200" alt="P04 Artistas"> | <img src="images/prototipo/P05-detalle-musico.png" width="200" alt="P05 Detalle de músico"> | <img src="images/prototipo/P05b-detalle-banda.png" width="200" alt="P05b Detalle de banda"> |

### Coleccionistas (HU05, HU06)

| P06 Coleccionistas | P07 Detalle de coleccionista |
| :---: | :---: |
| <img src="images/prototipo/P06-coleccionistas.png" width="200" alt="P06 Coleccionistas"> | <img src="images/prototipo/P07-detalle-coleccionista.png" width="200" alt="P07 Detalle de coleccionista"> |

### Formularios del álbum (HU07, HU08, HU09, HU11)

| P08 Crear álbum | P09 Agregar track | P10 Comentar álbum | P11 Agregar a mi colección |
| :---: | :---: | :---: | :---: |
| <img src="images/prototipo/P08-crear-album.png" width="200" alt="P08 Crear álbum"> | <img src="images/prototipo/P09-agregar-track.png" width="200" alt="P09 Agregar track"> | <img src="images/prototipo/P10-comentar-album.png" width="200" alt="P10 Comentar álbum"> | <img src="images/prototipo/P11-agregar-a-mi-coleccion.png" width="200" alt="P11 Agregar a mi colección"> |

### Acciones sobre artistas y premios (HU12–HU15)

| P12 Agregar músico | P13 Asociar álbum | P14 Premios | P15 Crear premio | P16 Asignar premio |
| :---: | :---: | :---: | :---: | :---: |
| <img src="images/prototipo/P12-agregar-musico-banda.png" width="160" alt="P12 Agregar músico a la banda"> | <img src="images/prototipo/P13-asociar-album-artista.png" width="160" alt="P13 Asociar álbum al artista"> | <img src="images/prototipo/P14-premios.png" width="160" alt="P14 Premios"> | <img src="images/prototipo/P15-crear-premio.png" width="160" alt="P15 Crear premio"> | <img src="images/prototipo/P16-asignar-premio.png" width="160" alt="P16 Asignar premio"> |

### Estados y retroalimentación

| Cargando | Vacío | Error | Toasts |
| :---: | :---: | :---: | :---: |
| <img src="images/prototipo/P02-estado-cargando.png" width="200" alt="Catálogo cargando"> | <img src="images/prototipo/P02-estado-vacio.png" width="200" alt="Catálogo vacío"> | <img src="images/prototipo/P02-estado-error.png" width="200" alt="Error al cargar el catálogo"> | <img src="images/prototipo/Toasts-retroalimentacion.png" width="200" alt="Toasts de éxito y error"> |

---

## Ajustes en Figma

Correcciones que no valía la pena seguir pidiendo a Stitch y se hicieron a mano en Figma.

| Ajuste | Detalle |
| :--- | :--- |
| ✅ Navegación | Interacciones de la tabla de transiciones, dos flujos (visitante y coleccionista) y enlaces del prototipo publicados en esta página y en Home. |
| ✅ Tamaño y scroll | Todas las pantallas a 390 × 844 con scroll vertical. La barra de estado, el header, la barra inferior y los botones flotantes quedan fijos. |
| ✅ Barra inferior | La misma en todas las pantallas con pestañas (ícono sobre texto y píldora con gradiente en la pestaña activa). |
| ✅ Barra de estado | Hora, señal, wifi y batería en todas las pantallas. |
| ✅ Header del coleccionista | Chip "Martín G. · Coleccionista" en todas las pantallas del coleccionista; abre P01 para cambiar de perfil. |
| ✅ Hero de artista | P05 (Rubén Blades) sigue el estilo de P05b (Queen); la foto ocupa todo el ancho en ambos. |
| ✅ Tarjetas de álbum | Título siempre de dos líneas y artista de una, para que todas las tarjetas midan lo mismo y no se solapen (P02, P02c, P07). |
| ✅ Portadas | Portadas reales en P03, P03c, P05 y P07. |
| ✅ P06 | Ícono de lupa en el campo de búsqueda. |
| ✅ P09 | Se quitó "Tiempo estimado". |
| ✅ P12 | Subtítulo "Queen" y músicos sin roles. |
| ✅ P13 | Subtítulo "Rubén Blades" y el año debajo de cada álbum. |
| ✅ P15 | Título "Nuevo premio". |
| ✅ P16 | Título "Asignar premio" sobre "Rubén Blades" y sin tarjeta de álbum. |
| ✅ Sheets P12, P13, P15, P16 | Mismo vidrio oscuro del sheet de P03c (relleno, sombras, desenfoque y borde). |
| ✅ P03 y P03c | El sello dice "Elektra" (valor de la API), no "Elektra Records". |
| ✅ P11 | Se quitaron "Disponible en estantería para reproducción · Visible" y la tarjeta "Este álbum se vinculará a tu perfil…"; el sheet queda ajustado a su contenido. |
| ✅ Toasts | La barra inferior de fondo es la de la app (Álbumes, Artistas, Coleccionistas). |

---

## Referencias visuales

Imágenes de inspiración que se le dieron a Stitch para el estilo *liquid glass* (no son pantallas de la app):

| | |
| :---: | :---: |
| <img src="images/prototipo/referencias/liquid-glass-kit-1.png" width="240" alt="Referencia: kit Liquid Glass 1"> | <img src="images/prototipo/referencias/liquid-glass-kit-2.png" width="240" alt="Referencia: kit Liquid Glass 2"> |

---

## Lineamientos de accesibilidad (anticipando el Sprint 3)

- Áreas táctiles de mínimo **48 × 48 dp**.
- Contraste mínimo de **4.5:1** para texto normal (texto claro `#F5F5FA` / `#C4C4D4` sobre vidrio oscuro).
- Textos en `sp` y diseño que tolere fuentes grandes; los textos largos pasan a dos líneas en vez de cortarse.
- Todo ícono o imagen con acción tiene una etiqueta descriptiva (será su `contentDescription`).
