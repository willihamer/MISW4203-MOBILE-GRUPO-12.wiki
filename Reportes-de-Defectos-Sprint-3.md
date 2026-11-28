# 🐞 Reportes de defectos — Sprint 3

Defectos encontrados por las **pruebas E2E con Espresso** y por las **pruebas aleatorias con Monkey** durante el Sprint 3 ([sección 1](#1-defectos-de-la-app)), y los defectos del Sprint 2 encontrados en dispositivos físicos que se corrigieron en este sprint, con su verificación de antes y después ([sección 2](#2-defectos-del-sprint-2-corregidos-y-verificados)). Cada uno tiene su causa, su solución y el issue donde se registró. Cada defecto sigue el [formato de la estrategia de pruebas](Estrategia-de-Pruebas-Sprint-3#10-gestión-de-defectos-y-reporte-de-resultados): issue con label `bug`, el label de la historia, el milestone del sprint, pasos, resultado esperado y obtenido, entorno, origen, severidad y evidencia.

**Cómo se encontraron:** antes de integrar HU12 se ejecutó la suite completa de 86 escenarios E2E en los dos emuladores de la [matriz de dispositivos](Estrategia-de-Pruebas-Sprint-3#5-diseño-de-las-pruebas-e2e): **Nexus 5 con Android 5.0 (API 21)** y **Medium Phone con API 37**. Fallaron cuatro escenarios. Se repitieron sobre `develop` sin los cambios de HU12 y fallaron igual, así que no los causaba la historia nueva. Cada falla se analizó con una captura de pantalla en el momento exacto en que ocurría, para separar los defectos de la app de los problemas de la prueba.

---

## 1. Defectos de la app

| Issue | Historias | Escenario E2E que lo detectó | Dispositivo | Severidad |
| :--- | :--- | :--- | :--- | :---: |
| [#132](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/132) Los avisos tapan la barra de navegación inferior y bloquean las pestañas | HU07 a HU12 | `HU10AddFavoriteArtistTest.elFavoritoApareceEnElDetalleDelColeccionista` y `HU11AddCollectorAlbumTest.agregaYApareceEnLaColeccion` | API 21 y API 37 | Media |
| [#133](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/133) El mensaje de error queda oculto en pantallas bajas | HU01, HU03 y HU05 | `AlbumErrorFlowTest.catalogoError500PermiteReintentar` | API 21 | Media |
| [#136](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/136) Un doble toque rápido al navegar cierra la app o abre la pantalla dos veces | Bienvenida, HU02, HU04 y HU06 | Monkey, semillas 34 y 56 (emulador) y 78 y 90 (Huawei); escenarios nuevos de `ProfileSelectionTest` | API 37 y Huawei Y9 2019 (API 28) | Alta |
| Sin issue: se corrigió dentro del [PR #131](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/131) de la historia | HU12 | `HU12AddBandMemberTest` | API 21 | Media |

### 1.1 Los avisos tapan la barra de navegación inferior — [#132](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/132)

**Qué pasaba:** al hacer una acción en un detalle (marcar un favorito, agregar un álbum a la colección, publicar un comentario, agregar un track o músicos, o crear un álbum), la app muestra un aviso de confirmación. Al volver a la lista, el aviso quedaba encima de la barra de navegación inferior. Durante unos 3 segundos, el toque a una pestaña lo recibía el aviso y la pestaña no cambiaba.

**Causa:** cada pantalla mostraba el aviso por su cuenta, sobre la raíz de la actividad y sin tener en cuenta la barra inferior. En los detalles la barra no se muestra, así que al volver a la lista aparecía debajo del aviso.

**Solución:** la actividad principal muestra ahora todos los avisos de la app (`MainActivity.showNotice()`). Cuando la barra está visible, el aviso se ancla encima de ella. Si la barra aparece mientras se ve el aviso, se reubica. Las pantallas de HU07 a HU12 usan la extensión `Fragment.showNotice()` en lugar de crear el aviso cada una.

| Antes | Después |
| :---: | :---: |
| <img src="images/bugs/aviso-tapa-barra-inferior-nexus5.png" width="260" alt="Antes: el aviso tapa la barra inferior"> | <img src="images/bugs/aviso-sobre-barra-inferior-corregido-nexus5.png" width="260" alt="Después: el aviso queda encima de la barra inferior"> |

**Corregido en:** [PR #134](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/134).

### 1.2 El mensaje de error queda oculto en pantallas bajas — [#133](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/133)

**Qué pasaba:** en el Nexus 5, cuando el catálogo no cargaba, el estado de error solo mostraba la ilustración del vinilo roto. El aviso "Error de sincronización", el título, el mensaje y el botón **Reintentar** quedaban debajo de la barra inferior. El usuario no veía qué había pasado si no desplazaba la pantalla.

**Causa:** el estado de error es el mismo componente en álbumes, artistas y coleccionistas. La ilustración de 160 dp, sumada al encabezado de la pantalla (título, perfil, búsqueda y filtros), no deja espacio para el texto en una pantalla de 640 dp de alto.

**Solución:** en pantallas de menos de 720 dp de alto se oculta la ilustración, que es decorativa (`values-h720dp`). Es el mismo criterio que ya usa el vinilo de la bienvenida. En pantallas más altas el estado de error no cambia.

| Antes | Después |
| :---: | :---: |
| <img src="images/bugs/error-oculto-pantalla-baja-nexus5.png" width="260" alt="Antes: solo se ve la ilustración"> | <img src="images/bugs/error-visible-pantalla-baja-corregido-nexus5.png" width="260" alt="Después: se ven el título y el mensaje"> |

**Corregido en:** [PR #134](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/134).

### 1.3 En Android 5 el teclado aplastaba la lista de músicos (HU12)

**Qué pasaba:** al abrir la hoja para agregar músicos a una banda, la búsqueda tomaba el foco y el teclado se abría solo. La lista de músicos quedaba sin espacio y los botones cortaban el texto.

**Solución:** el teclado solo se abre cuando el usuario toca la búsqueda, y los botones pueden ocupar dos líneas en lugar de cortar el texto. Se encontró al ejecutar las pruebas de la historia en Android 5 y se corrigió en el mismo [PR #131](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/131), antes de integrarla. El detalle está en [Pruebas de HU12](Pruebas-HU12#resultados).

### 1.4 Un doble toque rápido al navegar cierra la app — [#136](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/136)

**Qué pasaba:** en la bienvenida, tocar dos veces muy rápido **Entrar como coleccionista** o **Explorar como visitante** cerraba la app. En los listados, el mismo doble toque abría el detalle dos veces. Lo encontró Monkey, no Espresso: ningún escenario con guion toca dos veces el mismo botón.

**Causa:** el primer toque navega y `NavController` cambia el destino actual al instante, pero la pantalla nueva tarda unos milisegundos en dibujarse. El segundo toque pide la misma acción desde un destino donde ya no existe y `NavController` lanza `IllegalArgumentException`.

**Solución:** `Fragment.navigateSafely` ignora el segundo toque. Se usa en las 18 navegaciones de las 9 pantallas, y tres escenarios E2E nuevos cubren el doble toque. La evidencia de antes y después, con las seis semillas, está en [Resultados de pruebas § Monkey](Resultados-de-Pruebas-Sprint-3#monkey).

**Corregido en:** [PR #137](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/137).

---

## 2. Defectos del Sprint 2 corregidos y verificados

Cuatro defectos salieron de la prueba real en dispositivos físicos durante el [perfilamiento del Sprint 2](Perfilamiento-Sprint-2#6-defectos-encontrados), con la letra del sistema al 130 %. El quinto, [#119](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/119), salió de una prueba exploratoria de HU08. Ninguno lo detectaban las pruebas automatizadas, que corren con el tamaño de letra por defecto.

| Issue | Historias | Defecto | Origen | Severidad |
| :--- | :--- | :--- | :--- | :---: |
| [#123](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/123) | HU01, HU03 y HU05 | Los títulos de las pantallas principales se parten a mitad de palabra; en el Moto g41 el encabezado tapa el catálogo | Huawei Y9 2019, Honor X5d y Moto g41 | Alta |
| [#124](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/124) | HU05 y HU07 | Textos recortados: título "Nuevo álbum" y pestaña "Coleccionistas" | Huawei Y9 2019 | Baja |
| [#125](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/125) | HU07 | Enter en la descripción agrega líneas vacías y no cierra el teclado | Huawei Y9 2019 | Baja |
| [#126](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/126) | HU07 | El teclado tapa el campo de descripción y no se ve lo que se escribe | Huawei Y9 2019 | Media |
| [#119](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/119) | HU02 y HU08 | La duración de un track se guarda y se muestra con formatos distintos (`3:25` y `03:25`) | Prueba exploratoria | Media |

**Cómo se verificó.** Cada defecto se reprodujo en el emulador Medium Phone (API 37) con dos APK y el mismo recorrido:
- **Antes:** `vinilos-debug.apk` del [release v2.0.0](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/releases/tag/v2.0.0), la versión en la que se reportaron. No se usó `develop`, porque la [revisión de accesibilidad](Accesibilidad-Sprint-3) ya había cambiado el encabezado de las pantallas.
- **Después:** la rama `fix/bugs-123-126-letra-grande-y-teclado`, con los commits `f5a99a4` (#123 a #126) y `7f30d02` (#119).

Para simular los teléfonos se cambió el tamaño de letra y la densidad del emulador con `adb shell settings put system font_scale` y `adb shell wm density`:
- **#124, #125 y #126:** letra al 130 % y densidad de 480 dpi (360 dp de ancho), las mismas condiciones del Huawei Y9 2019 registradas en los issues.
- **#123:** se exageró a letra al 150 % y 320 dp de ancho, para comprobar que la corrección aguanta un caso más exigente que el reportado.

### 2.1 Los títulos se parten a mitad de palabra — [#123](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/123)

**Causa:** el título compartía la fila con el buscador y el chip de perfil, así que le quedaba poco ancho y Android partía la palabra para que cupiera.

**Solución:** los títulos de Álbumes, Artistas, Coleccionistas y Nuevo álbum usan el estilo `Widget.Vinilos.ScreenTitle`:
- Ocupan una sola línea a todo el ancho.
- Respetan el tamaño de letra del sistema mientras quepa.
- Si no cabe, el texto se reduce hasta 20 sp y, como último recurso, termina en puntos suspensivos.

| | Álbumes | Artistas | Coleccionistas |
| :---: | :---: | :---: | :---: |
| **Antes** | <img src="images/bugs/fix123-antes-albumes-emulador.png" width="200" alt="Antes: Álb um es en tres líneas"> | <img src="images/bugs/fix123-antes-artistas-emulador.png" width="200" alt="Antes: Arti sta s en tres líneas"> | <img src="images/bugs/fix123-antes-coleccionistas-emulador.png" width="200" alt="Antes: Colecci onistas en dos líneas"> |
| **Después** | <img src="images/bugs/fix123-despues-albumes-emulador.png" width="200" alt="Después: Álbumes en una línea"> | <img src="images/bugs/fix123-despues-artistas-emulador.png" width="200" alt="Después: Artistas en una línea"> | <img src="images/bugs/fix123-despues-coleccionistas-emulador.png" width="200" alt="Después: Coleccionistas en una línea"> |

En modo coleccionista, el encabezado de v2.0.0 ocupaba toda la pantalla y el catálogo no se podía desplazar. Es el mismo bloqueo que se vio en el Moto g41, y deja inalcanzable el botón **Crear álbum**. Con la corrección, el encabezado ocupa su espacio normal.

<img src="images/bugs/fix123-antes-catalogo-bloqueado-emulador.png" width="200" alt="Antes: el título partido letra por letra llena la pantalla y bloquea el catálogo">

### 2.2 Textos recortados — [#124](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/124)

**Causa:** el título del formulario y la etiqueta de las pestañas tenían un ancho fijo y cortaban el texto sin indicarlo.

**Solución:** el título usa el mismo estilo de [#123](#21-los-títulos-se-parten-a-mitad-de-palabra--123). La etiqueta de la pestaña ocupa todo el ancho de la pestaña, se reduce hasta 9 sp y termina en puntos suspensivos si aún no cabe: "Coleccioni…" en lugar de "Coleccionist".

| Antes | Después (130 %) | Después (150 % y 320 dp) |
| :---: | :---: | :---: |
| <img src="images/bugs/fix124-antes-nuevo-album-emulador.png" width="200" alt="Antes: el título dice Nu…"> | <img src="images/bugs/fix124-despues-nuevo-album-emulador.png" width="200" alt="Después: el título dice Nuevo álbum"> | <img src="images/bugs/fix124-despues-extremo-nuevo-album-emulador.png" width="200" alt="Después, con letra al 150 %: Nuevo álbum completo"> |

### 2.3 Enter en la descripción no cierra el teclado — [#125](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/125)

**Causa:** la descripción es un campo de varias líneas, así que el teclado mostraba la tecla Enter (↵), que agrega un salto de línea.

**Solución:** el teclado recibe un campo de una línea con la acción **Listo** (✓), que cierra el teclado y quita el foco. El campo sigue mostrando el texto en varias líneas. Se agregó la prueba E2E `HU07CreateAlbumTest.listoEnLaDescripcionCierraElTecladoSinAgregarLineas`.

**Prueba:** se escribió "Grabacion en vivo de 1984" y se tocó la tecla de acción del teclado tres veces. En el después, entre un toque y otro se volvió a tocar el campo, porque el teclado ya se había cerrado.

| | Antes | Después |
| :--- | :--- | :--- |
| Tecla del teclado | Enter (↵) | Listo (✓) |
| Teclado tras tocarla | Sigue abierto | Se cierra las tres veces |
| Texto guardado en el campo | `"Grabacion en vivo de 1984\n\n\n"` | `"Grabacion en vivo de 1984"` |
| Captura | <img src="images/bugs/fix125-antes-enter-no-cierra-emulador.png" width="200" alt="Antes: el teclado sigue abierto con la tecla Enter"> | <img src="images/bugs/fix125-despues-listo-cierra-teclado-emulador.png" width="200" alt="Después: el teclado se cerró y el texto no tiene líneas vacías"> |

### 2.4 El teclado tapa la descripción — [#126](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/126)

**Causa:** la app dibuja de borde a borde (*edge-to-edge*). En ese modo, `adjustResize` ya no encoge el contenido al abrir el teclado, así que el campo con foco quedaba detrás de él.

**Solución:** `MainActivity` suma la altura del teclado al margen inferior del contenedor. El formulario se encoge y se desplaza solo hasta el campo con foco.

| Antes | Después |
| :---: | :---: |
| <img src="images/bugs/fix126-antes-teclado-tapa-descripcion-emulador.png" width="220" alt="Antes: el teclado tapa el campo de descripción"> | <img src="images/bugs/fix126-despues-descripcion-visible-emulador.png" width="220" alt="Después: la descripción y el texto se ven encima del teclado"> |

### 2.5 Las duraciones de los tracks mezclan formatos — [#119](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/119)

**Causa:** la duración se guardaba tal como la escribía el usuario, y se aceptaban minutos de uno o de dos dígitos. Los datos semilla del backend usan un dígito (`5:05`).

**Solución:** `formatTrackDuration` (en `data/model/TrackDuration.kt`) lleva toda duración a `mm:ss`. Se aplica al enviar un track nuevo y al mostrar los del detalle, incluidos los datos semilla. La validación pasó del ViewModel al mismo archivo y tiene sus pruebas unitarias en `TrackDurationTest`.

| Antes | Después |
| :---: | :---: |
| `5:05 · 6:29 · 04:24 · 3:20` | `05:05 · 06:29 · 04:24 · 03:20` |
| <img src="images/bugs/fix119-antes-duraciones-mezcladas-emulador.png" width="220" alt="Antes: duraciones con formatos mezclados"> | <img src="images/bugs/fix119-despues-duraciones-mmss-emulador.png" width="220" alt="Después: todas las duraciones en mm:ss"> |

La verificación usó las canciones que ya tenía *Buscando América* en el backend compartido, sin crear datos nuevos.

### 2.6 Observación: otros textos con letra grande

La corrección de #123 y #124 cubre los títulos de las pantallas y las pestañas. Con letra grande, otros textos todavía parten palabras a la mitad:
- **Emulador, letra al 150 % y 320 dp:** el nombre del álbum en las tarjetas del catálogo ("Busc / ando A…") y los botones **Cancelar** y **Guardar álbum**.
- **Honor X5d y Moto g41 físicos, letra al 130 %:** se vio durante el [perfilamiento del 27 de noviembre](Perfilamiento-Sprint-3).

El caso más visible está en el detalle de la banda (HU12), al ir a agregar un músico. El botón **"+ Agregar músico"** y el ícono de la sección dejan al encabezado **"Integrantes"** el ancho de una sola letra, y el título se dibuja en vertical, una letra por línea. El chip del integrante también se parte en "Rubé / n Bl…".

<img src="images/bugs/obs-honor-hu12-integrantes-vertical.png" width="240" alt="Encabezado Integrantes dibujado en vertical, una letra por línea, junto al botón Agregar músico">

En el Moto g41, también con la letra al 130 %, se ve más: los chips de los integrantes de Queen parten los nombres en "Rubé / n B…", "Fre / ddi…" y "Roge / r T…".

<img src="images/bugs/obs-moto-hu12-integrantes-partidos.png" width="240" alt="Moto g41: chips de integrantes con los nombres partidos a mitad de palabra">

Otros textos del mismo recorrido que parten una palabra a la mitad:

| HU07 Nuevo álbum | HU02 Detalle del álbum |
| :---: | :---: |
| <img src="images/bugs/obs-honor-hu07-cancelar-partido.png" width="200" alt="Botón Cancela r partido en dos líneas"> | <img src="images/bugs/obs-honor-hu02-canciones-partido.png" width="200" alt="Encabezado Canci ones partido junto a Agregar track"> |
| El botón se parte en **"Cancela / r"**. | El encabezado se parte en **"Canci / ones"** junto al botón **Agregar track**. |

Los textos que terminan en puntos suspensivos, como los botones "Cance…" y "Agr…" de la hoja para agregar músicos o los nombres largos de las listas, son el comportamiento esperado: el texto se recorta sin partir palabras.

La app se puede usar completa: los botones responden y las secciones se entienden por su contenido. Se deja como observación de baja severidad, sin issue. La solución es la misma de los títulos: que esos encabezados ocupen su propia línea sobre el botón, o que reduzcan el texto antes de cortar una palabra, y que los botones puedan ocupar dos líneas completas.

<img src="images/bugs/obs-extremo-botones-partidos-emulador.png" width="200" alt="Emulador con letra al 150 %: los botones Cancelar y Guardar álbum se parten">

**Corregidos en:** [PR #135](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/135), commits `f5a99a4` y `7f30d02`.

---

## 3. Fallas de las pruebas que no eran defectos de la app

Dos fallas venían del guion de la prueba, no de la app. Se corrigió la prueba y no se registró issue de defecto.

| Escenario | Qué pasaba | Corrección |
| :--- | :--- | :--- |
| `HU11AddCollectorAlbumTest.agregaYApareceEnLaColeccion` | Además del defecto [#132](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/132), la prueba buscaba "Ana" en toda la pantalla. El chip de perfil también dice "Ana", así que la prueba lo tocaba, cambiaba de perfil y terminaba en la bienvenida. | La prueba busca a "Ana" solo dentro de la lista de coleccionistas. |
| `HU01AlbumCatalogTest.filtraPorGenero` | Fallaba de forma intermitente, solo dentro de la suite completa. `ListAdapter` aplica el filtro en segundo plano y Espresso no lo espera, así que a veces la prueba tomaba la fila de la lista anterior. | La prueba espera a que el filtro esté aplicado antes de buscar el álbum. Pasó 5 de 5 veces seguidas. |

**Corregidas en:** [PR #134](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/134).

---

## 4. Verificación

Después de las correcciones se ejecutó de nuevo la suite completa sobre la misma versión:

| Ejecución | Resultado |
| :--- | :--- |
| Espresso, 86 escenarios, Nexus 5 API 21 | 86 de 86 |
| Espresso, 86 escenarios, Medium Phone API 37 | 86 de 86 |
| Pruebas unitarias | 169 casos, 0 fallos |
| Android Lint, reglas por defecto | 0 avisos |

Después de corregir los defectos del Sprint 2 ([sección 2](#2-defectos-del-sprint-2-corregidos-y-verificados)), el 27 de noviembre se repitieron las pruebas sobre la rama del [PR #135](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/135):

| Ejecución | Resultado |
| :--- | :--- |
| Pruebas unitarias | 173 casos, 0 fallos (incluye `TrackDurationTest`) |
| Android Lint, reglas por defecto | 0 avisos |
| Espresso, 87 escenarios, Medium Phone API 37 | 86 de 87 (incluye el escenario nuevo de #125) |
| Espresso, 90 escenarios, Medium Phone API 37, con la corrección de [#136](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/136) | 90 de 90 |

El escenario que falló fue `HU09AddCommentTest.recrearLaActividadConservaElBorrador`, con `RootViewWithoutFocusException` justo después de recrear la actividad. Es intermitente y no lo causa la corrección:
- En corridas aisladas falló en 3 de 7 con la rama del PR.
- También falló en `develop` sin los cambios.

Es una falla de la prueba, que no espera a que la actividad recreada recupere el foco, no de la app.

Los defectos encontrados en pruebas manuales y en dispositivos físicos están en los [issues con label `bug`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=label%3Abug).

---

Volver al [Sprint 3](Sprint-3#artefactos-de-prueba).
