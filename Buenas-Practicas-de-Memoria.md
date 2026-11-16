# 🧠 Buenas prácticas de memoria — Sprint 2

Esta página explica cómo Vinilos controla el consumo de memoria en las historias de las iteraciones 1 y 2. Forma parte del [desempeño del Sprint 2](Sprint-2#desempeno) y responde a este criterio de evaluación:

| Criterio de evaluación | Puntos | Dónde está |
| :--- | :---: | :--- |
| La aplicación evidencia el uso de buenas prácticas para el consumo de memoria | 10 | [1. Caché con `LruCache`](#1-caché-en-memoria-con-lrucache) · [2. Imágenes con Glide](#2-imágenes-con-glide) · [3. Ciclo de vida de las vistas](#3-ciclo-de-vida-de-las-vistas) · [4. Objetos y contexto](#4-objetos-y-contexto) |

En la retroalimentación del avance del Sprint 2, el tutor pidió: *"Revisen los recursos de caching dados en el curso"*. Por eso se aplicaron las técnicas de caché de los codelabs: `LruCache` en los repositorios y `DiskCacheStrategy` en Glide.

**Código relacionado:**
- [PR #120](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/120): HU06 y `LruCache` en los tres repositorios.
- [PR #94](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/94): cancelación de cargas repetidas.
- Release [v2.0.0](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/releases/tag/v2.0.0).

La concurrencia para evitar ANR y las microoptimizaciones están en [Concurrencia y microoptimizaciones](Concurrencia-y-Microoptimizaciones).

---

## Por qué importa

Android le asigna a cada app un *heap* limitado, que en teléfonos de gama baja con Android 5 puede ser de pocas decenas de MB. Pasarse de ese límite tiene dos consecuencias:

- **`OutOfMemoryError`:** la app se cierra.
- **Recolecciones de basura frecuentes:** pausan el hilo principal y hacen que la interfaz se trabe.

En Vinilos la memoria se va sobre todo en dos cosas:
1. Los datos que se guardan para no repetir consultas a BackVynils.
2. Las imágenes de portadas y artistas, que en el backend vienen en resoluciones grandes. Una foto de 800 × 800 px ocupa unos 2,5 MB decodificada en ARGB_8888.

## 1. Caché en memoria con `LruCache`

Los repositorios guardan lo que ya consultaron, así que volver a una pantalla no repite la petición. El botón de reintentar fuerza la red con `forceRefresh`.

Los listados (catálogo, artistas y coleccionistas) son una sola lista por repositorio. Los **detalles**, en cambio, crecen con cada pantalla que abre el usuario. Por eso se guardan en una `LruCache` con tope, en lugar de un mapa sin límite.

| Repositorio | Qué guarda | Estructura | Tope |
| :--- | :--- | :--- | :---: |
| [`AlbumRepositoryImpl`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/blob/develop/app/src/main/java/co/edu/uniandes/vinilos/data/repository/AlbumRepositoryImpl.kt) | Catálogo (HU01) | Una lista | 1 lista |
| | Detalle de álbum con sus tracks (HU02, HU08) | `LruCache<Int, Album>` | 30 álbumes |
| [`ArtistRepositoryImpl`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/blob/develop/app/src/main/java/co/edu/uniandes/vinilos/data/repository/ArtistRepositoryImpl.kt) | Listado de músicos y bandas (HU03) | Una lista | 1 lista |
| | Detalle de músico o banda (HU04), por tipo e id | `LruCache<Pair<ArtistType, Int>, Artist>` | 30 artistas |
| [`CollectorRepositoryImpl`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/blob/develop/app/src/main/java/co/edu/uniandes/vinilos/data/repository/CollectorRepositoryImpl.kt) | Listado de coleccionistas (HU05) | Una lista | 1 lista |
| | Detalle con favoritos y álbumes (HU06) | `LruCache<Int, CollectorDetail>` | 20 coleccionistas |

**Por qué `LruCache`:**
- **Acotada:** al llegar al tope descarta el elemento usado hace más tiempo (*least recently used*), así que la memoria no crece sin límite mientras el usuario navega.
- **Segura entre hilos:** sus operaciones son sincronizadas, y los repositorios la usan desde corrutinas en `Dispatchers.IO`.
- **Funciona en la JVM:** se usa `androidx.collection.LruCache` y no `android.util.LruCache`, para que las pruebas unitarias la ejerciten de verdad.

**Cuándo se actualiza la caché:**
- **Crear un álbum (HU07):** invalida el catálogo y guarda el álbum creado en la caché de detalle.
- **Agregar un track (HU08):** actualiza en memoria el detalle ya consultado, sin pedir otra vez el álbum.
- **Reintentar en cualquier pantalla:** vuelve a la red.

```kotlin
/** Detalles ya consultados por id: LruCache limita cuántos se guardan y descarta los menos usados. */
private val detailCache = LruCache<Int, CollectorDetail>(MAX_CACHED_DETAILS)

override suspend fun getCollector(id: Int, forceRefresh: Boolean): CollectorDetail = withContext(dispatcher) {
    val cached = detailCache[id]
    if (cached != null && !forceRefresh) {
        cached
    } else {
        coroutineScope {
            val collector = async { network.getCollector(id) }
            val albums = async { network.getCollectorAlbums(id) }
            collector.await().copy(albums = albums.await())
        }.also { detailCache.put(id, it) }
    }
}
```

**Verificación:** `AlbumRepositoryTest` consulta 31 álbumes distintos, más que el tope de 30. Después comprueba dos cosas:
- El álbum más reciente sale de la caché sin llamar a la red.
- El primero, que fue descartado, vuelve a pedirse a la red.

Además, `CollectorRepositoryTest` verifica la caché por id, `forceRefresh` y que una falla parcial no deja guardado un detalle incompleto.

## 2. Imágenes con Glide

Todas las imágenes remotas se cargan con [Glide](https://bumptech.github.io/glide/), la librería que recomienda el curso. Por defecto Glide tiene:

- **Caché de memoria:** una `LruResourceCache` dimensionada según la memoria del dispositivo, y un *pool* que reutiliza los `Bitmap` en lugar de crear uno nuevo por imagen.
- **Caché de disco:** con la estrategia `AUTOMATIC`. Volver a ver una portada no la descarga de nuevo.
- **Ciclo de vida:** `Glide.with(view)` o `Glide.with(fragment)` ligan la petición a la pantalla. Al salir, las descargas pendientes se cancelan y los recursos vuelven al *pool*.

En las pantallas de HU06 se afinaron dos opciones más:

| Práctica | Dónde | Qué ahorra |
| :--- | :--- | :--- |
| **Decodificar al tamaño de la vista** con `override(px)`: 80 dp para el avatar del artista favorito y 168 dp para la portada de la colección. | [`FavoritePerformerAdapter`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/blob/develop/app/src/main/java/co/edu/uniandes/vinilos/ui/collector/detail/FavoritePerformerAdapter.kt), [`CollectorAlbumAdapter`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/blob/develop/app/src/main/java/co/edu/uniandes/vinilos/ui/collector/detail/CollectorAlbumAdapter.kt) | Una foto de 800 × 800 px se guarda como un *bitmap* del tamaño en que se muestra. En un avatar de 80 dp a 3x son 240 × 240 px: unos 0,23 MB en lugar de 2,5 MB. |
| **`DiskCacheStrategy.RESOURCE`:** en disco se guarda la imagen ya reducida, no el original. | Los mismos adaptadores | Al volver a la pantalla se lee y decodifica un archivo pequeño, sin repetir la reducción. |
| ***Placeholder* y error con vectores livianos**, del tipo de artista cuando se conoce. | Todos los adaptadores con imagen | No se reserva otro *bitmap* mientras carga ni cuando la URL del backend falla. |

```kotlin
/** La foto se decodifica al tamaño del avatar, no al de la imagen original del backend. */
private val imageSize = binding.root.resources.getDimensionPixelSize(R.dimen.vn_favorite_avatar_size)

Glide.with(binding.image)
    .load(remoteImage(performer.image))
    .override(imageSize)
    .diskCacheStrategy(DiskCacheStrategy.RESOURCE)
    .placeholder(placeholder)
    .error(placeholder)
    .centerCrop()
    .into(binding.image)
```

En las demás listas (catálogo, artistas, álbumes del artista e integrantes), Glide reduce la imagen al tamaño de la vista con su comportamiento por defecto y usa la caché `AUTOMATIC`. Llevar `override` y `RESOURCE` a esos adaptadores es la siguiente mejora.

## 3. Ciclo de vida de las vistas

Un *fragment* sobrevive a su vista: al navegar hacia adelante, la vista se destruye pero el *fragment* queda en la pila. Si conserva referencias a la vista anterior, esa jerarquía no se puede liberar.

| Práctica | Dónde | Qué evita |
| :--- | :--- | :--- |
| **El *binding* se libera en `onDestroyView`** (`_binding = null`). | Los 10 *fragments* y *bottom sheets* con vista | Retener toda la jerarquía de vistas mientras el *fragment* está en la pila. |
| **Los `RecyclerView` sueltan su *adapter*** en `onDestroyView`. El *adapter* guarda los `ViewHolder`, que apuntan a las vistas. | Listado y detalle de coleccionistas (HU05, HU06) | Que los *adapters* mantengan vivas las vistas de una pantalla que ya no existe. |
| **`LiveData` se observa con `viewLifecycleOwner`**, no con el *fragment*. | Los *fragments* que observan datos | Observadores duplicados y referencias a vistas destruidas al volver a una pantalla. |
| **Las animaciones se cancelan** al salir de la pantalla. | *Skeleton* del listado de coleccionistas | Que un animador infinito siga referenciando la vista. |
| **Los datos viven en el ViewModel**, que sobrevive a la rotación. `SavedStateHandle` solo guarda ids y el texto de búsqueda. | ViewModels de detalle y listados | Volver a descargar y crear los datos en cada rotación, y guardar objetos grandes en el *bundle*. |
| **Los listados tienen tamaño fijo** con `setHasFixedSize(true)`, y `ListAdapter` solo redibuja lo que cambió. | Catálogo, artistas y coleccionistas | Remedir la lista y crear vistas de más en cada actualización. |

## 4. Objetos y contexto

| Práctica | Dónde | Qué evita |
| :--- | :--- | :--- |
| **Contenedor de dependencias con el contexto de la aplicación.** `AppContainer` se crea una sola vez en `VinilosApplication`, y los repositorios no guardan vistas ni actividades. | [`VinilosApplication`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/blob/develop/app/src/main/java/co/edu/uniandes/vinilos/VinilosApplication.kt), [`AppContainer`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/blob/develop/app/src/main/java/co/edu/uniandes/vinilos/di/AppContainer.kt) | Fugas de una `Activity` retenida por un objeto de larga vida. |
| **Una sola instancia de Retrofit, OkHttp y de cada repositorio.** | `AppContainer` | Varios *pools* de conexiones y varias cachés con los mismos datos. |
| **Objetos reutilizados en los adaptadores.** El formateador del precio se crea una vez por *adapter*, y el tamaño de la imagen una vez por `ViewHolder`. | `CollectorAlbumAdapter`, `FavoritePerformerAdapter` | Crear objetos en cada `bind` al desplazarse, que luego recoge el recolector de basura. |
| **Modelos inmutables** (`data class` con `val`), con DTO separados de los modelos de la app. | `data/model`, `data/network/dto` | Copias defensivas y estados inconsistentes compartidos entre pantallas. |

## 5. Cómo se mide

- **Pruebas unitarias:** límite y desalojo de la `LruCache`, caché por id y `forceRefresh` en los tres repositorios.
- **Perfilamiento:** los resultados están en [Perfilamiento del Sprint 2](Perfilamiento-Sprint-2). El [análisis de desempeño](Estrategia-de-Pruebas-Sprint-2#7-análisis-de-desempeño) recorre las historias en tres dispositivos. Revisa que la memoria vuelva a estabilizarse al regresar de un detalle, que no aparezcan recolecciones de basura continuas al desplazarse por las listas, y que el uso de memoria no crezca al abrir y cerrar detalles varias veces.
