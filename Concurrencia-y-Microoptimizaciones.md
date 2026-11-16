# ⚡ Concurrencia y microoptimizaciones — Sprint 2

Cómo Vinilos evita los errores *Application Not Responding* (ANR) y qué microoptimizaciones se aplicaron en las historias de las iteraciones 1 y 2. Forma parte del [desempeño del Sprint 2](Sprint-2#desempeno) y responde a estos criterios de evaluación:

| Criterio de evaluación | Puntos | Dónde está |
| :--- | :---: | :--- |
| La aplicación evidencia el uso de buenas prácticas para evitar ANRs | 10 | [1. Concurrencia](#1-concurrencia-para-evitar-anr) |
| La aplicación evidencia el uso de micro-optimizaciones | 5 | [2. Microoptimizaciones](#2-microoptimizaciones) |
| La wiki incluye un detalle de las micro-optimizaciones realizadas | 3 | [2. Microoptimizaciones](#2-microoptimizaciones) y [3. Análisis con Lint](#3-análisis-con-android-lint) |

Las prácticas de consumo de memoria están en [Buenas prácticas de memoria](Buenas-Practicas-de-Memoria).

**Código relacionado:** [PR #91](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/91) (Android 5 y pantallas pequeñas) · [PR #92](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/92) (correcciones de Lint) · [PR #94](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/94) (microoptimizaciones y cancelación de cargas repetidas)

---

## 1. Concurrencia para evitar ANR

### 1.1 El problema

Cada app Android tiene un único **hilo principal**, que atiende los eventos del usuario y dibuja la interfaz. Para que la interfaz sea fluida, cada cuadro debe dibujarse en unos 16 ms. Si el hilo principal se ocupa en una tarea larga, como esperar la red, la interfaz se congela; si no responde en **5 segundos**, Android muestra el diálogo de ANR.

Todas las historias de Vinilos consultan la API REST de BackVynils, y esas consultas pueden tardar segundos. Por eso **ninguna petición de red corre en el hilo principal**: se ejecutan en **corrutinas de Kotlin**, como enseña el codelab del curso.

### 1.2 Cómo fluye una consulta

```mermaid
sequenceDiagram
    participant F as Fragment (hilo principal)
    participant VM as ViewModel (viewModelScope, Main)
    participant R as Repositorio (Dispatchers.IO)
    participant SA as Service Adapter + Retrofit
    participant API as BackVynils
    F->>VM: evento (abrir pantalla, reintentar, guardar)
    VM->>VM: cancela la carga anterior y publica UiState.Loading
    VM->>R: llama a una función suspend
    R->>SA: withContext(Dispatchers.IO)
    SA->>API: HTTP
    API-->>SA: JSON
    SA-->>R: modelo de la app o AppError
    R-->>VM: resultado (de vuelta en Main)
    VM-->>F: LiveData con UiState.Success o UiState.Error
```

Mientras la red responde, el hilo principal queda libre: la interfaz muestra la carga y sigue atendiendo toques, desplazamientos y la tecla atrás.

### 1.3 Prácticas aplicadas

| Práctica | Dónde está en el código | Qué evita |
| :--- | :--- | :--- |
| **Repositorios *main-safe*.** Toda consulta de red corre dentro de `withContext(Dispatchers.IO)`, el *dispatcher* para entrada y salida. | [`AlbumRepositoryImpl`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/blob/develop/app/src/main/java/co/edu/uniandes/vinilos/data/repository/AlbumRepositoryImpl.kt), [`ArtistRepositoryImpl`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/blob/develop/app/src/main/java/co/edu/uniandes/vinilos/data/repository/ArtistRepositoryImpl.kt), [`CollectorRepositoryImpl`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/blob/develop/app/src/main/java/co/edu/uniandes/vinilos/data/repository/CollectorRepositoryImpl.kt) | Bloquear el hilo principal mientras se espera la red. Los ViewModels pueden llamar al repositorio sin preocuparse por el hilo. |
| **Funciones `suspend` de Retrofit**, sin *callbacks*. | [`VinilosApi`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/blob/develop/app/src/main/java/co/edu/uniandes/vinilos/data/network/VinilosApi.kt) (9 endpoints) | Código secuencial y legible, que se suspende en lugar de bloquear el hilo. |
| **Corrutinas lanzadas desde `viewModelScope`.** | Los 9 ViewModels que consultan datos | Trabajo huérfano: si el usuario sale de la pantalla y el ViewModel se destruye, sus corrutinas se cancelan solas. |
| **Peticiones en paralelo.** El listado de artistas (HU03) pide músicos y bandas a la vez, y el detalle del coleccionista (HU06) pide su contacto y sus álbumes a la vez. Las dos usan `async` y las esperan con `await` dentro de `coroutineScope`. | [`ArtistRepositoryImpl.getArtists`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/blob/develop/app/src/main/java/co/edu/uniandes/vinilos/data/repository/ArtistRepositoryImpl.kt), [`CollectorRepositoryImpl.getCollector`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/blob/develop/app/src/main/java/co/edu/uniandes/vinilos/data/repository/CollectorRepositoryImpl.kt) | Esperar dos peticiones seguidas: el tiempo total es el de la más lenta, no la suma de ambas. |
| **Un reintento cancela la carga anterior.** Cada ViewModel guarda el `Job` de su carga y lo cancela antes de lanzar otra. | Detalle de álbum, listado y detalle de coleccionistas y, con el [PR #94](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/94), catálogo de álbumes, listado y detalle de artistas | Peticiones duplicadas y que una respuesta lenta pise a la más reciente. |
| **Sin doble envío en los formularios.** Mientras se guarda, un segundo toque en "Guardar" o "Agregar" no lanza otra petición. | [`CreateAlbumViewModel`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/blob/develop/app/src/main/java/co/edu/uniandes/vinilos/ui/album/create/CreateAlbumViewModel.kt) (HU07), [`AddTrackViewModel`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/blob/develop/app/src/main/java/co/edu/uniandes/vinilos/ui/album/track/AddTrackViewModel.kt) (HU08) | Crear dos veces el mismo álbum o track. |
| **Cancelación cooperativa.** El Service Adapter traduce los errores de red a `AppError`, pero vuelve a lanzar `CancellationException`. | [`NetworkServiceAdapter`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/blob/develop/app/src/main/java/co/edu/uniandes/vinilos/data/network/NetworkServiceAdapter.kt) | Que una corrutina cancelada se trate como un error y siga trabajando. |
| **Diferencias de las listas fuera del hilo principal.** Los listados usan `ListAdapter`, que calcula con `DiffUtil`, en un hilo de fondo, qué elementos cambiaron. | 6 adaptadores: álbumes, artistas, álbumes del artista, integrantes, coleccionistas y selector de coleccionista | Recalcular y redibujar toda la lista en el hilo principal en cada cambio. |
| **Imágenes en segundo plano.** Glide descarga y decodifica las portadas y fotos fuera del hilo principal, ligado al ciclo de vida de la pantalla. | [`RemoteImages.kt`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/blob/develop/app/src/main/java/co/edu/uniandes/vinilos/ui/common/RemoteImages.kt) y los adaptadores | Bloquear la interfaz al cargar imágenes de la red. |
| **Dispatcher inyectable.** Los repositorios reciben el *dispatcher* en el constructor (por defecto `Dispatchers.IO`). | Repositorios y 10 clases de prueba unitaria con `MainDispatcherRule` o `UnconfinedTestDispatcher` | Pruebas lentas o intermitentes: en las pruebas, las corrutinas corren de forma determinista. |

### 1.4 El código

**Repositorio *main-safe*** (HU02, detalle de álbum):

```kotlin
override suspend fun getAlbum(id: Int, forceRefresh: Boolean): Album = withContext(dispatcher) {
    val cached = detailCache[id]
    if (cached != null && !forceRefresh) cached
    else network.getAlbum(id).also { detailCache.put(id, it) }
}
```

**Peticiones en paralelo** (HU03, listado de artistas):

```kotlin
coroutineScope {
    val musiciansDeferred = async { network.getMusicians() }
    val bandsDeferred = async { network.getBands() }
    val combined = (musiciansDeferred.await() + bandsDeferred.await()).sortedBy { it.name.lowercase() }
    combined.also { artistsCache = it }
}
```

**Corrutina desde el ViewModel que cancela la carga anterior** (HU04, detalle de artista):

```kotlin
fun load(forceRefresh: Boolean = false) {
    // Un reintento cancela la carga anterior: la respuesta más lenta no pisa a la más reciente
    loadJob?.cancel()
    _state.value = UiState.Loading
    loadJob = viewModelScope.launch {
        _state.value = try {
            UiState.Success(repository.getArtist(artistId, artistType, forceRefresh))
        } catch (e: AppError) {
            UiState.Error(e.detailMessageRes())
        }
    }
}
```

### 1.5 Cómo se verifica

- **Pruebas unitarias:** los ViewModels y repositorios se prueban con un *dispatcher* de prueba (`MainDispatcherRule`), incluido el doble envío de HU08 (`AddTrackViewModelTest`).
- **Pruebas E2E:** `NetworkIdlingResource` cuenta las peticiones en curso y Espresso espera a que terminen, sin `Thread.sleep`. La suite completa pasa en Android 5.0 (API 21) y en API 37.
- **Perfilamiento:** la [estrategia de pruebas](Estrategia-de-Pruebas-Sprint-2#7-análisis-de-desempeño) define cómo comprobar con el CPU Profiler que no hay trabajo de red en el hilo principal ni diálogos de ANR.

---

## 2. Microoptimizaciones

Las microoptimizaciones son mejoras pequeñas y preventivas: cada una ahorra poco, pero en un dispositivo con recursos limitados cada ahorro cuenta (capítulo 12 del curso). Se aplicaron en tres frentes: las que hacen parte del diseño de la app, las que encontró Android Lint y las que salieron de revisar el código contra el capítulo 12.

### 2.1 Desde el diseño de la app

| Microoptimización | Dónde está | Qué ahorra |
| :--- | :--- | :--- |
| **View Binding en lugar de `findViewById`**, la API que el capítulo 11 identifica como de las más costosas en energía | Todas las pantallas | Recorrer el árbol de vistas para buscar cada elemento. |
| **Patrón `ViewHolder` con `ListAdapter` y `DiffUtil`** | Los 6 listados | Crear una vista por cada fila y redibujar toda la lista en cada cambio. |
| **Fondo de pantalla una sola vez**, en el tema (`windowBackground`), y no repetido en cada layout | [`themes.xml`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/blob/develop/app/src/main/res/values/themes.xml) | *Overdraw*: pintar varias veces el mismo píxel. |
| **`android:baselineAligned="false"`** en filas horizontales con pesos | Formulario de álbum (HU07), hoja de agregar track y detalle de álbum (HU08) | Una medición extra para alinear textos. En el formulario de HU07 también evitó que el botón "Guardar álbum" se recortara en pantallas de 360 dp ([PR #91](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/91)). |
| **R8 en la versión release** (`optimization { enable = true }`) | [`build.gradle.kts`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/blob/develop/app/build.gradle.kts) | Código y clases sin uso en el APK. |

### 2.2 Corregidas con Android Lint

Con el [PR #92](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/92) se corrigieron todos los avisos de Lint con sus reglas por defecto. Entre ellos:
- **Recursos sin uso:** se eliminaron la pantalla `ComingSoonFragment`, su *layout* y sus textos, que ya no se usaban.
- **Íconos vectoriales:** usan colores directos para que los PNG que se generan para Android 5 y 6 salgan correctos (`VectorRaster`).
- **Atributos de versiones nuevas:** se marcaron con `tools:targetApi` los que Android 5 ignora.
- **Formato de números según la configuración regional** (`String.format` con `Locale`).
- **Accesibilidad:** descripciones de imágenes decorativas. Las únicas reglas desactivadas, en [`lint.xml`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/blob/develop/app/lint.xml), son las que sugieren actualizar versiones de librerías, que el equipo dejó fijas a propósito para el curso.

### 2.3 Revisión del código contra el capítulo 12

En el [PR #94](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/94):

| Microoptimización | Dónde está | Antes | Después |
| :--- | :--- | :--- | :--- |
| **Compilar una sola vez la expresión regular de la búsqueda** | [`TextSearch.kt`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/blob/develop/app/src/main/java/co/edu/uniandes/vinilos/ui/common/TextSearch.kt) | `Regex("\\p{Mn}+")` se compilaba en cada llamada: por cada elemento del listado y por cada letra escrita. | Una constante que se compila una vez. |
| **Normalizar los textos de búsqueda una sola vez** | Catálogo de álbumes (HU01), artistas (HU03) y coleccionistas (HU05) | Cada letra volvía a normalizar el nombre, el sello y los artistas de todos los elementos: objetos nuevos dentro del ciclo de filtrado, el caso que el capítulo 12 recomienda evitar. | Cada elemento guarda su clave de búsqueda al cargar el listado (`withSearchKeys`); la búsqueda solo compara textos. |
| **`setHasFixedSize(true)` en los listados** | Catálogo, artistas y coleccionistas | El `RecyclerView` se volvía a medir cada vez que cambiaban sus elementos. | Como ocupa todo su contenedor, su tamaño no depende del contenido y no se vuelve a medir. |
| **Quitar ids sin uso** | 7 *layouts* (9 ids) | Con View Binding, cada `android:id` genera un campo en la clase de binding. | Sin campos generados innecesarios. |
| **Unificar textos duplicados** | `strings.xml` | "Requerido", "Cancelar", "Este campo es obligatorio", "Todos", "Sin resultados" y "Agregar track" estaban dos veces. | Un solo recurso para cada uno. |

### 2.4 Lo que se evaluó y no se cambió

| Opción del capítulo 12 | Decisión |
| :--- | :--- |
| `ArrayMap` o `SparseArray` en lugar de `HashMap` | Las cachés de los repositorios se escriben desde corrutinas en `Dispatchers.IO`, que puede usar varios hilos. Necesitan una estructura segura entre hilos (`ConcurrentHashMap`), y `ArrayMap` y `SparseArray` no lo son. |
| Arreglos de tipos primitivos en lugar de colecciones de objetos | La app no maneja colecciones grandes de números: sus listas son de álbumes, artistas y coleccionistas. |

---

## 3. Análisis con Android Lint

Lint se ejecuta con sus reglas por defecto en cada integración y, para esta revisión, también con **todas sus reglas activadas** (`checkAllWarnings`), que incluye reglas de desempeño que vienen apagadas.

| Ejecución | Antes | Después |
| :--- | :---: | :---: |
| Reglas por defecto | 59 avisos (después del [PR #91](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/91)) | **0** ([PR #92](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/92)) |
| Todas las reglas | 85 avisos | **72** ([PR #94](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/94)) |

Detalle de la ejecución con todas las reglas:

| Regla | Categoría | Antes | Después | Por qué quedan |
| :--- | :--- | :---: | :---: | :--- |
| `UnusedIds` | Performance | 38 | 31 | Se usan a través de View Binding, que Lint no reconoce. Se verificó uno por uno contra el código y las pruebas. |
| `DuplicateStrings` | Application Size | 9 | 3 | El nombre de la app frente al título de bienvenida, y los títulos de sección frente a las etiquetas de la barra inferior: dicen lo mismo, pero tienen funciones distintas. |
| `SelectableText` | Usability | 37 | 37 | Sugiere permitir copiar textos; es de usabilidad, no de desempeño. |
| `NegativeMargin` | Usability | 1 | 1 | Margen negativo intencional en el diseño del detalle de artista. |

**Cómo reproducirlo:**

```powershell
# Reglas por defecto
.\gradlew.bat lintDebug
# El reporte queda en app/build/reports/lint-results-debug.html
```

Para la ejecución con todas las reglas, agregar temporalmente `lint { checkAllWarnings = true }` dentro de `android { }` en `app/build.gradle.kts`.

---

Volver al [Sprint 2](Sprint-2#desempeno).
