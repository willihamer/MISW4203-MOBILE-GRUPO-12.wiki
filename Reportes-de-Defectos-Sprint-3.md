# 🐞 Reportes de defectos — Sprint 3

Defectos encontrados por las **pruebas E2E con Espresso** durante el Sprint 3, con su causa, su solución y el issue donde se registraron. Cada defecto sigue el [formato de la estrategia de pruebas](Estrategia-de-Pruebas-Sprint-3#10-gestión-de-defectos-y-reporte-de-resultados): issue con label `bug`, el label de la historia, el milestone del sprint, pasos, resultado esperado y obtenido, entorno, origen, severidad y evidencia.

**Cómo se encontraron:** antes de integrar HU12 se ejecutó la suite completa de 86 escenarios E2E en los dos emuladores de la [matriz de dispositivos](Estrategia-de-Pruebas-Sprint-3#5-diseño-de-las-pruebas-e2e): **Nexus 5 con Android 5.0 (API 21)** y **Medium Phone con API 37**. Fallaron cuatro escenarios. Se repitieron sobre `develop` sin los cambios de HU12 y fallaron igual, así que no los causaba la historia nueva. Cada falla se analizó con una captura de pantalla en el momento exacto en que ocurría, para separar los defectos de la app de los problemas de la prueba.

---

## 1. Defectos de la app

| Issue | Historias | Escenario E2E que lo detectó | Dispositivo | Severidad |
| :--- | :--- | :--- | :--- | :---: |
| [#132](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/132) Los avisos tapan la barra de navegación inferior y bloquean las pestañas | HU07 a HU12 | `HU10AddFavoriteArtistTest.elFavoritoApareceEnElDetalleDelColeccionista` y `HU11AddCollectorAlbumTest.agregaYApareceEnLaColeccion` | API 21 y API 37 | Media |
| [#133](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/133) El mensaje de error queda oculto en pantallas bajas | HU01, HU03 y HU05 | `AlbumErrorFlowTest.catalogoError500PermiteReintentar` | API 21 | Media |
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

---

## 2. Fallas de las pruebas que no eran defectos de la app

Dos fallas venían del guion de la prueba, no de la app. Se corrigió la prueba y no se registró issue de defecto.

| Escenario | Qué pasaba | Corrección |
| :--- | :--- | :--- |
| `HU11AddCollectorAlbumTest.agregaYApareceEnLaColeccion` | Además del defecto [#132](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/132), la prueba buscaba "Ana" en toda la pantalla. El chip de perfil también dice "Ana", así que la prueba lo tocaba, cambiaba de perfil y terminaba en la bienvenida. | La prueba busca a "Ana" solo dentro de la lista de coleccionistas. |
| `HU01AlbumCatalogTest.filtraPorGenero` | Fallaba de forma intermitente, solo dentro de la suite completa. `ListAdapter` aplica el filtro en segundo plano y Espresso no lo espera, así que a veces la prueba tomaba la fila de la lista anterior. | La prueba espera a que el filtro esté aplicado antes de buscar el álbum. Pasó 5 de 5 veces seguidas. |

**Corregidas en:** [PR #134](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/134).

---

## 3. Verificación

Después de las correcciones se ejecutó de nuevo la suite completa sobre la misma versión:

| Ejecución | Resultado |
| :--- | :--- |
| Espresso, 86 escenarios, Nexus 5 API 21 | 86 de 86 |
| Espresso, 86 escenarios, Medium Phone API 37 | 86 de 86 |
| Pruebas unitarias | 169 casos, 0 fallos |
| Android Lint, reglas por defecto | 0 avisos |

Los defectos encontrados en pruebas manuales y en dispositivos físicos están en los [issues con label `bug`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues?q=label%3Abug).

---

Volver al [Sprint 3](Sprint-3#artefactos-de-prueba).
