# 🛡️ Buenas prácticas: memoria, ANR y accesibilidad — Sprint 3

Cómo Vinilos controla el consumo de memoria, evita los errores *Application Not Responding* (ANR) y mejora la accesibilidad en las **doce historias** del proyecto. Mantiene las prácticas del Sprint 2 y suma las de HU09 a HU12 y la revisión de accesibilidad. Forma parte del [desempeño del Sprint 3](Sprint-3#desempeno) y responde a estos criterios de evaluación:

| Criterio de evaluación | Puntos | Dónde está |
| :--- | :---: | :--- |
| La wiki incluye descripción de las buenas prácticas usadas para mejorar consumo de memoria, evitar ANRs y mejorar accesibilidad | 2 | Esta página |
| La aplicación evidencia el uso de buenas prácticas para consumo de memoria | 6 | [1. Memoria](#1-memoria) |
| La aplicación evidencia el uso de buenas prácticas para evitar ANRs | 6 | [2. ANR](#2-anr) |
| La aplicación evidencia el uso de buenas prácticas para accesibilidad | 8 | [3. Accesibilidad](#3-accesibilidad) |

**Páginas relacionadas:**
- [Buenas prácticas de memoria del Sprint 2](Buenas-Practicas-de-Memoria): detalle con código.
- [Concurrencia y microoptimizaciones del Sprint 2](Concurrencia-y-Microoptimizaciones).
- [Microoptimizaciones del Sprint 3](Microoptimizaciones-Sprint-3).
- [Accesibilidad del Sprint 3](Accesibilidad-Sprint-3): diagnóstico y evidencias.
- [Perfilamiento del Sprint 2](Perfilamiento-Sprint-2).

**Código relacionado:**
- [PR #120](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/120): `LruCache`.
- [PR #94](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/94): cancelación de cargas.
- [PR #128](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/128): accesibilidad.
- [PR #127](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/127), [PR #130](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/130), [PR #129](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/129) y [PR #131](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/131): HU09 a HU12.

---

## 1. Memoria

Android le asigna a cada app un *heap* limitado, que en un teléfono de gama baja con Android 5 puede ser de pocas decenas de MB. Pasarse causa un `OutOfMemoryError`; acercarse provoca recolecciones de basura que pausan la interfaz. En Vinilos la memoria se va en los datos guardados para no repetir consultas y en las imágenes del backend.

### 1.1 Cachés acotadas con `LruCache`

| Repositorio | Detalle en caché | Tope | Cómo lo actualizan las historias de escritura |
| :--- | :--- | :---: | :--- |
| `AlbumRepositoryImpl` | Álbum con tracks y comentarios (HU02) | 30 | HU07 invalida el catálogo; HU08 agrega el track y **HU09 agrega el comentario** al detalle en memoria, sin volver a pedir el álbum. |
| `ArtistRepositoryImpl` | Músico o banda (HU04) | 30 | **HU12** guarda la banda con sus integrantes nuevos y descarta las demás bandas, porque en BackVynils un músico pertenece a una sola banda. |
| `CollectorRepositoryImpl` | Coleccionista con favoritos y colección (HU06) | 20 | **HU11 agrega el álbum** a la colección en memoria; **HU10 consulta primero la caché** para saber si el artista ya es favorito. |

`LruCache` descarta el elemento usado hace más tiempo al llegar al tope, así que la memoria no crece mientras el usuario navega. Además es segura entre hilos y los repositorios la usan desde `Dispatchers.IO`.

### 1.2 Imágenes con Glide

- **Por defecto:** caché de memoria con *pool* de *bitmaps*, caché de disco y peticiones ligadas al ciclo de vida de la pantalla.
- **En el detalle del coleccionista** (HU06, HU10 y HU11), las fotos y portadas se decodifican al tamaño de la vista con `override(px)` y se guardan reducidas con `DiskCacheStrategy.RESOURCE`. Un avatar de 80 dp ocupa unos 0,23 MB en lugar de 2,5 MB.
- **Íconos vectoriales livianos** como *placeholder* y error, también en la selección de músicos de HU12.

### 1.3 Ciclo de vida de las vistas

- **El *binding* se libera** en `onDestroyView`, en todos los *fragments* y *bottom sheets*, incluidas las hojas de HU09, HU11 y HU12.
- **`LiveData` se observa con `viewLifecycleOwner`.**
- **Los datos viven en el ViewModel** y sobreviven a la rotación; `SavedStateHandle` solo guarda ids, borradores y el texto de búsqueda.
- **Los detalles se refrescan desde la caché** con `refreshFromCache()` al volver de una hoja (álbum, artista y coleccionista), sin repetir la descarga.
- **Listas con `ListAdapter` y `setHasFixedSize(true)`.** En la selección de músicos de HU12, al cambiar la selección solo se redibujan las filas que cambiaron.

### 1.4 Objetos y contexto

`AppContainer` vive en `VinilosApplication` con el contexto de la aplicación: hay una sola instancia de Retrofit, OkHttp y cada repositorio, y ninguno guarda vistas ni actividades. Los modelos son inmutables y los objetos costosos se crean una vez por *adapter*; las claves de búsqueda se calculan una vez por carga.

---

## 2. ANR

Android tiene un solo hilo principal para la interfaz. Si no responde en **5 segundos**, muestra el diálogo de ANR, y una tarea larga en ese hilo traba los cuadros de 16 ms.

| Práctica | Dónde | Qué evita |
| :--- | :--- | :--- |
| **Repositorios *main-safe*:** toda petición corre en `withContext(Dispatchers.IO)`. | Los tres repositorios, incluidas las operaciones de HU09 a HU12 | Bloquear el hilo principal esperando la red. |
| **Funciones `suspend` de Retrofit**, sin *callbacks*. | `VinilosApi` | Código anidado y trabajo fuera de control. |
| **Corrutinas en `viewModelScope`.** | Todos los ViewModels que consultan datos | Trabajo huérfano: al salir de la pantalla las corrutinas se cancelan. |
| **Peticiones en paralelo** con `async` y `await`. | Artistas (HU03), detalle del coleccionista (HU06), músicos disponibles y `POST` de cada integrante (HU12) | Esperar peticiones seguidas: el tiempo total es el de la más lenta. |
| **Cancelar la carga anterior** al reintentar (`loadJob?.cancel()`). | Catálogo, detalles y listados, y selección de músicos (HU12) | Peticiones duplicadas y respuestas viejas que pisan a las nuevas. |
| **Sin doble envío:** mientras se guarda, otro toque no envía la solicitud de nuevo. | Crear álbum (HU07), track (HU08), comentario (HU09), favorito (HU10), colección (HU11) y músicos (HU12) | Escrituras repetidas y trabajo de red innecesario. |
| **Cancelación cooperativa:** el Service Adapter vuelve a lanzar `CancellationException`. | `NetworkServiceAdapter` | Que una corrutina cancelada siga trabajando como si fuera un error. |
| **Diferencias de listas en segundo plano** con `ListAdapter` y `DiffUtil`. | Todas las listas | Recalcular la lista en el hilo principal. |
| **Imágenes en segundo plano** con Glide. | Todos los adaptadores con imagen | Descargar y decodificar en el hilo principal. |

La verificación se hace con pruebas unitarias con *dispatcher* de prueba, entre ellas las de doble envío de HU08, HU11 y HU12. Las pruebas E2E sincronizan con `NetworkIdlingResource`, y el perfilamiento confirma que no hay trabajo de red en el hilo principal.

---

## 3. Accesibilidad

La revisión con Accessibility Scanner y TalkBack está en [Accesibilidad del Sprint 3](Accesibilidad-Sprint-3). Estas son las prácticas que quedaron en el código:

| Práctica | Dónde | Para quién |
| :--- | :--- | :--- |
| **Área táctil de 48 dp como mínimo** (`vn_touch_target`) en botones de ícono, filtros y acciones. Los filtros del catálogo y de artistas pasaron de 36 a 48 dp. | Estilos `Widget.Vinilos.*`; catálogo y artistas | Personas con poca precisión motriz. |
| **Contraste suficiente:** se corrigió el enlace al artista (2,99:1), los botones de HU08 (3,43:1) y de HU09 (2,65:1), los botones del selector de fecha de HU07 (2,52:1) y la etiqueta «PRO» de la bienvenida (4,42:1). Los textos de ayuda y error quedaron por encima de 7:1. | Colores y fondos de botones; `ThemeOverlay.Vinilos.DatePicker` | Baja visión y uso con mucha luz. |
| **Títulos como encabezados** (`setAccessibilityHeading`). | Catálogos de álbumes, artistas y coleccionistas; detalles de álbum, coleccionista y artista (incluidas sus secciones «Integrantes» y «Álbumes»), y las hojas de HU08, HU09, HU11 y HU12 | Navegación por encabezados con TalkBack. |
| **Foco en el primer campo con error:** `bindFormSubmit` marca el campo como inválido y lee el motivo. | Crear álbum (HU07), track (HU08), comentario (HU09) y colección (HU11) | Usuarios de TalkBack, que no ven el error en rojo. |
| **Errores y resultados anunciados** (`accessibilityLiveRegion`) y confirmaciones con Snackbar, que TalkBack lee. | Errores de envío de las hojas; búsqueda sin resultados de HU12; favorito (HU10) y músicos agregados (HU12) | Saber el resultado de una acción sin buscarlo. |
| **Estado expuesto una sola vez:** la descripción del favorito dice el estado o la acción («Está en mis favoritos» o «Agregar a mis favoritos», HU10), y cada músico de P12 se anuncia como casilla seleccionada o no (HU12), sin repetir el estado. | `ArtistDetailFragment`, `MusicianOptionAdapter` | Entender qué está activo sin depender del color. |
| **Imágenes:** las que aportan información tienen descripción; las decorativas se ocultan a TalkBack. | Portadas, fotos de artistas, íconos de fondo | Que TalkBack no lea elementos sin sentido. |
| **Texto que escala:** tamaños en `sp`, títulos y botones que pasan a dos líneas en lugar de cortarse, y cabeceras que se leen completas con fuente al 150 %. | Catálogo, artistas, formularios, el detalle de banda y la hoja de HU12 | Personas que agrandan la fuente del sistema. |
| **Sin teclado inesperado:** en Android 5, la hoja de HU12 no abre el teclado sola. | `AddBandMemberBottomSheet` | Que la lista no quede tapada al abrir la hoja. |
| **Opciones solo donde aplican:** las acciones del coleccionista no aparecen en modo visitante. | HU07 a HU12 | Menos elementos que recorrer con TalkBack. |

Las pruebas de HU07, HU08 y HU11 verifican el error que Android expone en el campo al lector de pantalla. La revisión con Scanner y TalkBack sigue la [sección 8 de la estrategia de pruebas](Estrategia-de-Pruebas-Sprint-3#8-revisión-de-accesibilidad).

---

Volver al [Sprint 3](Sprint-3#desempeno).
