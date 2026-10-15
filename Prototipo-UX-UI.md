# 🎨 Prototipo UX/UI

| | |
| :--- | :--- |
| **Prototipo navegable** | Se publica al conectar los flujos (visitante y coleccionista) |
| **Archivo de diseño** | [Vinilos APP en Figma](https://www.figma.com/design/catkjQFyU8dTXPvyGDPYbF/Vinilos-APP?node-id=0-1) |
| **Responsable** | Juan Diego Bolaños |
| **Herramientas** | Google Stitch (generación de pantallas) + Figma (componentes y transiciones) |
| **Sistema de diseño** | Material Design 3 |
| **Tamaño de frame** | 360 × 800 dp (Android compacto) |

---

## Decisión de UX: selección de perfil

El backend no maneja autenticación, pero las HU distinguen dos roles: **visitante** (HU01–HU06) y **coleccionista** (HU07–HU08). Por eso la app abre con una **pantalla de selección de perfil**. Ambos perfiles navegan igual; el coleccionista además ve las acciones de escritura (**crear álbum** y **agregar track**).

---

## Inventario de pantallas

| ID | Pantalla | HU | Datos que muestra (según la API) | Acciones |
| :---: | :--- | :---: | :--- | :--- |
| P01 | Selección de perfil | — | — | Elegir Visitante o Coleccionista |
| P02 | Catálogo de álbumes | HU01 | Portada, nombre, artista, año | Abrir detalle · Crear álbum *(coleccionista)* |
| P03 | Detalle de álbum | HU02 | Portada, nombre, fecha, género, sello, descripción, artistas, tracks (nombre y duración) | Abrir artista · Agregar track *(coleccionista)* |
| P04 | Listado de artistas | HU03 | Imagen, nombre, tipo (músico/banda) | Abrir detalle |
| P05 | Detalle de artista | HU04 | Imagen, nombre, descripción, fecha de nacimiento o de creación, álbumes, músicos (si es banda) | Abrir álbum |
| P06 | Listado de coleccionistas | HU05 | Nombre | Abrir detalle |
| P07 | Detalle de coleccionista | HU06 | Nombre, teléfono, correo, artistas favoritos, álbumes | Abrir álbum · Abrir artista |
| P08 | Crear álbum | HU07 | Nombre, URL de portada, fecha, descripción, género, sello | Guardar · Cancelar |
| P09 | Agregar track | HU08 | Nombre, duración (`mm:ss`) | Guardar · Cancelar |

**Estados que debe tener cada listado y detalle:** cargando, contenido, vacío y error con botón de reintentar.

**Valores cerrados de la API** (para los desplegables de P08):
- Género: Classical, Salsa, Rock, Folk.
- Sello discográfico: Sony Music, EMI, Discos Fuentes, Elektra, Fania Records.

---

## Componentes

| Componente | Dónde se usa | Variantes |
| :--- | :--- | :--- |
| Top app bar | Todas | Con flecha atrás · con acción de cambiar perfil |
| Bottom navigation | P02, P04, P06 | Álbumes · Artistas · Coleccionistas (activo / inactivo) |
| Tarjeta de álbum | P02, P05, P07 | Grilla |
| Ítem de artista | P03, P04, P07 | Músico · Banda |
| Ítem de coleccionista | P06 | — |
| Fila de track | P03 | — |
| Chip | P03, P04 | Género · tipo de artista |
| Botón flotante (FAB) | P02, P03 | Solo visible para coleccionista |
| Campo de texto | P08, P09 | Normal · con error · deshabilitado |
| Menú desplegable | P08 | Género · sello |
| Selector de fecha | P08 | — |
| Snackbar | P08, P09 | Éxito · error |
| Estado vacío / error | Listados y detalles | Con ilustración y botón de reintentar |

---

## Transiciones

```mermaid
flowchart LR
    P01[P01 Selección de perfil] -->|Visitante / Coleccionista| P02
    subgraph Navegación inferior
      P02[P02 Catálogo de álbumes]
      P04[P04 Listado de artistas]
      P06[P06 Listado de coleccionistas]
    end
    P02 -->|toca álbum| P03[P03 Detalle de álbum]
    P02 -->|FAB coleccionista| P08[P08 Crear álbum]
    P08 -->|guardar| P02
    P03 -->|toca artista| P05[P05 Detalle de artista]
    P03 -->|FAB coleccionista| P09[P09 Agregar track]
    P09 -->|guardar| P03
    P04 -->|toca artista| P05
    P05 -->|toca álbum| P03
    P06 -->|toca coleccionista| P07[P07 Detalle de coleccionista]
    P07 -->|toca álbum| P03
    P07 -->|toca artista| P05
```

| Desde | Evento | Hacia | Animación sugerida |
| :--- | :--- | :--- | :--- |
| P01 | Elegir perfil | P02 | Dissolve |
| P02 / P04 / P06 | Tocar pestaña de la barra inferior | P02 / P04 / P06 | Instantánea |
| P02 | Tocar tarjeta de álbum | P03 | Push izquierda |
| P02 | Tocar FAB *(coleccionista)* | P08 | Slide arriba |
| P08 | Guardar / Cancelar | P02 | Slide abajo (+ snackbar al guardar) |
| P03 | Tocar artista | P05 | Push izquierda |
| P03 | Tocar FAB *(coleccionista)* | P09 | Slide arriba |
| P09 | Guardar / Cancelar | P03 | Slide abajo (+ snackbar al guardar) |
| P04 | Tocar artista | P05 | Push izquierda |
| P05 | Tocar álbum | P03 | Push izquierda |
| P06 | Tocar coleccionista | P07 | Push izquierda |
| P07 | Tocar álbum / artista | P03 / P05 | Push izquierda |
| Cualquier detalle o formulario | Flecha atrás | Pantalla anterior | Back |
| Top app bar | Cambiar perfil | P01 | Dissolve |

---

## Capturas

*Exportar cada frame desde Figma y subirlo a la carpeta `images/prototipo/` de esta wiki.*

| P01 | P02 | P03 |
| :---: | :---: | :---: |
| `<captura>` | `<captura>` | `<captura>` |

| P04 | P05 | P06 |
| :---: | :---: | :---: |
| `<captura>` | `<captura>` | `<captura>` |

| P07 | P08 | P09 |
| :---: | :---: | :---: |
| `<captura>` | `<captura>` | `<captura>` |

---

## Lineamientos de accesibilidad (anticipando el Sprint 3)

- Áreas táctiles de mínimo **48 × 48 dp**.
- Contraste mínimo de **4.5:1** para texto normal.
- Textos en `sp` y diseño que tolere fuentes grandes.
- Todo ícono o imagen con acción tiene una etiqueta descriptiva (será su `contentDescription`).
