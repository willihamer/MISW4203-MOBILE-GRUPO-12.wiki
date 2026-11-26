# ⚙️ Microoptimizaciones — Sprint 3

Detalle de las microoptimizaciones de Vinilos en las **doce historias** del proyecto. Mantiene las del Sprint 2 y suma las de HU09 a HU12. Forma parte del [desempeño del Sprint 3](Sprint-3#desempeno) y responde a estos criterios de evaluación:

| Criterio de evaluación | Puntos | Dónde está |
| :--- | :---: | :--- |
| La aplicación evidencia el uso de micro-optimizaciones | 5 | [1](#1-desde-el-diseño-de-la-app), [2](#2-corregidas-con-android-lint), [3](#3-revisión-del-código-contra-el-capítulo-12) y [4](#4-en-las-historias-del-sprint-3) |
| La wiki incluye un detalle de las micro-optimizaciones realizadas | 2 | Esta página y [5. Análisis con Android Lint](#5-análisis-con-android-lint) |

Las microoptimizaciones son mejoras pequeñas y preventivas: cada una ahorra poco, pero en un dispositivo con recursos limitados cada ahorro cuenta (capítulo 12 del curso). Las prácticas de memoria, ANR y accesibilidad están en [Buenas prácticas del Sprint 3](Buenas-Practicas-Sprint-3).

**Código relacionado:**
- [PR #91](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/91): Android 5 y pantallas pequeñas.
- [PR #92](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/92): correcciones de Lint.
- [PR #94](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/94): microoptimizaciones del capítulo 12.
- [PR #131](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/131): HU12 y revisión del Sprint 3.

---

## 1. Desde el diseño de la app

| Microoptimización | Dónde está | Qué ahorra |
| :--- | :--- | :--- |
| **View Binding en lugar de `findViewById`**, la API que el capítulo 11 identifica como de las más costosas en energía. | Todas las pantallas. `findViewById` solo se usa una vez por acción: para la raíz de la actividad, donde se muestran los avisos, y para el contenedor de la hoja de HU12, al fijar su altura. | Recorrer el árbol de vistas para buscar cada elemento. |
| **Patrón `ViewHolder` con `ListAdapter` y `DiffUtil`.** | Todas las listas, incluidas las de comentarios (HU09), favoritos (HU10), colección (HU11) y músicos (HU12) | Crear una vista por fila y redibujar toda la lista en cada cambio. |
| **Fondo de pantalla una sola vez**, en el tema (`windowBackground`). | `themes.xml` | *Overdraw*: pintar varias veces el mismo píxel. |
| **`android:baselineAligned="false"`** en las filas horizontales con pesos. | 9 *layouts*, entre ellos los formularios de HU07 a HU09, las hojas de HU11 y HU12 y la fila de cada músico | Una medición extra para alinear textos. En HU07 también evitó que "Guardar álbum" se recortara en pantallas de 360 dp. |
| **R8 en la versión release.** | `build.gradle.kts` | Código y clases sin uso en el APK. |

## 2. Corregidas con Android Lint

Con el [PR #92](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/92) se corrigieron todos los avisos de Lint con sus reglas por defecto. Entre ellos:
- recursos sin uso, como la pantalla `ComingSoonFragment` y sus textos;
- íconos vectoriales con colores directos, para que los PNG de Android 5 y 6 salgan correctos;
- atributos de versiones nuevas marcados con `tools:targetApi`;
- formato de números según la configuración regional.

Desde entonces, Lint con las reglas por defecto se mantiene en 0 avisos en `develop`.

## 3. Revisión del código contra el capítulo 12

En el [PR #94](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/94):

| Microoptimización | Dónde está | Antes | Después |
| :--- | :--- | :--- | :--- |
| **Expresión regular de la búsqueda compilada una vez** | `TextSearch.kt` | Se compilaba en cada llamada: por cada elemento y cada letra escrita. | Una constante. |
| **Claves de búsqueda normalizadas una sola vez** (`withSearchKeys`) | Álbumes (HU01), artistas (HU03), coleccionistas (HU05) y, desde este sprint, músicos de HU12 | Cada letra volvía a normalizar los textos de todos los elementos. | Cada elemento guarda su clave al cargar; la búsqueda solo compara textos. |
| **`setHasFixedSize(true)`** | Catálogo, artistas, coleccionistas y, desde este sprint, la lista de músicos de HU12 | El `RecyclerView` se volvía a medir con cada cambio. | No se vuelve a medir. |
| **Ids sin uso eliminados** | 7 *layouts* | Cada `android:id` genera un campo de binding. | Sin campos innecesarios. |
| **Textos duplicados unificados** | `strings.xml` | Seis textos repetidos. | Un recurso para cada uno. |

## 4. En las historias del Sprint 3

| Microoptimización | Dónde está | Qué ahorra |
| :--- | :--- | :--- |
| **Solo se redibujan las filas que cambiaron de selección.** | `MusicianOptionAdapter` (HU12) | Redibujar toda la lista en cada toque. |
| **Pertenencia a la banda con un `HashSet`.** | `ArtistRepositoryImpl.getAvailableMusicians` (HU12) | Buscar en una lista por cada músico. |
| **Detalle actualizado en memoria, sin otra consulta.** | Comentario (HU09), colección (HU11) e integrantes (HU12), con `refreshFromCache()` | Repetir `GET` del álbum, del coleccionista o de la banda después de guardar. |
| **Verificación de duplicados en la caché antes de la red.** | Favoritos (HU10) y colección (HU11) | Un `GET` extra cuando el dato ya está en memoria. |
| **Imágenes decodificadas al tamaño de la vista** (`override`) **y guardadas reducidas** (`DiskCacheStrategy.RESOURCE`). | Detalle del coleccionista: favoritos (HU10) y colección (HU11) | *Bitmaps* del tamaño original del backend. |
| **Ids sin uso eliminados:** `vinyl` (álbumes del artista), `price_helper` (hoja de HU11) y `loading_container` (carga de artistas). | 3 *layouts* | Campos de binding innecesarios. |
| **Textos duplicados unificados:** "Agregando…" en un recurso compartido (`action_adding`) para HU08, HU11 y HU12, y "Agregar músico" en uno solo. | `strings.xml` y sus referencias | Recursos repetidos en el APK. |

## 5. Análisis con Android Lint

Lint se ejecuta con sus reglas por defecto en cada integración y, para estas revisiones, también con **todas las reglas activadas** (`checkAllWarnings`), que incluye reglas de desempeño que vienen apagadas.

| Ejecución | Sprint 2 | Con HU09 a HU12 | Después de la revisión |
| :--- | :---: | :---: | :---: |
| Reglas por defecto | 0 | 0 | **0** |
| Todas las reglas | 72 | 83 | **80** |

| Regla | Categoría | Avisos | Por qué quedan |
| :--- | :--- | :---: | :--- |
| `UnusedIds` | Performance | 26 | Se usan a través de View Binding, que Lint no reconoce. Se verificó cada uno contra el código y las pruebas. |
| `DuplicateStrings` | Application Size | 3 | El nombre de la app frente al título de bienvenida, y los títulos de sección frente a la barra inferior: dicen lo mismo, pero cumplen funciones distintas. |
| `SelectableText` | Usability | 50 | Sugiere permitir copiar textos; es de usabilidad, no de desempeño. |
| `NegativeMargin` | Usability | 1 | Margen negativo intencional en el detalle de artista. |

El aumento de 72 a 83 viene de las pantallas nuevas de HU09 a HU12 y de la revisión de accesibilidad, que agregaron textos e ids. La revisión de este sprint lo bajó a 80.

**Cómo reproducirlo:**

```powershell
.\gradlew.bat lintDebug
# Reporte: app/build/reports/lint-results-debug.html
```

Para la ejecución con todas las reglas, agregar temporalmente `lint { checkAllWarnings = true }` dentro de `android { }` en `app/build.gradle.kts`.

---

Volver al [Sprint 3](Sprint-3#desempeno).
