# Diseño de arquitectura

Vinilos utiliza Kotlin, Fragments, layouts XML y componentes de Android Jetpack. La arquitectura combina MVVM, Repository y Service Adapter para organizar la presentación, el estado de pantalla y el acceso a datos.

## 1. Alcance

El diseño comprende HU01-HU05: catálogo y detalle de álbumes, listado y detalle de artistas y listado de coleccionistas. Incluye las vistas de componentes, paquetes y clases, así como la construcción de objetos y el manejo del estado de pantalla.

## 2. Vista de componentes

![Diagrama de componentes](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/images/arquitectura-sprint-2/01.png)

La capa UI reúne los Fragments, los layouts XML y los ViewModels. Los Fragments capturan las acciones del usuario y observan el estado publicado mediante LiveData. Los ViewModels gestionan las consultas y el estado de cada pantalla. La capa de datos agrupa los repositorios, los modelos y el acceso a la API REST. Las vistas presentan estados de carga, contenido y error con reintento.

Los ViewModels requieren los contratos AlbumRepository, ArtistRepository y CollectorRepository, proporcionados por sus implementaciones. Los repositorios mantienen una caché en memoria y utilizan NetworkServiceAdapter para consultar la red. El adaptador transforma DTO en modelos y traduce los errores; requiere VinilosApi, cuya implementación genera Retrofit para comunicarse con BackVynils. El adaptador conserva la cancelación de corrutinas y los repositorios ejecutan las consultas fuera del hilo principal.

## 3. Vista de paquetes

![02. Paquetes UML](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/images/arquitectura-sprint-2/02.png)

El espacio de nombres base es `co.edu.uniandes.vinilos`. `MainActivity` aloja el grafo de navegación y `ui.profile` conserva la selección de visitante o coleccionista.

| Paquete | Contenido representativo |
| --- | --- |
| `ui` | `album.list/detail/create/track/comment/collection`, `artist.list/detail`, `collector.list/detail`, `common`, `profile` |
| `di` | AppContainer |
| `data.repository` | Interfaces de repositorio e implementaciones |
| `data.model` | Album, Artist, Collector, CollectorDetail, CollectorAlbum, CollectorAlbumStatus, NewCollectorAlbum, Comment, NewComment, Track, Performer, Genre, ArtistType y Profile |
| `data.network` | VinilosApi, NetworkServiceAdapter, AppError y NetworkIdlingResource |
| `data.network.dto` | Clases de transferencia para los recursos de la API |
| `data.network.mapper` | Funciones de conversión DTO → modelo |

Las dependencias corresponden a las importaciones entre paquetes. Por ejemplo, `ui → data.network` representa el uso de AppError; `ui → di`, el acceso a AppContainer; y `data.network → data.network.mapper`, la conversión de DTO a modelos. Los subpaquetes de UI se agrupan por funcionalidad para facilitar la lectura.

Dentro de UI, las funcionalidades utilizan `ui.common`, mientras ViewModelFactory conoce sus ViewModels. Esta colaboración genera dependencias en ambos sentidos entre esos subpaquetes.

## 4. Cobertura de historias de usuario

| HU | Funcionalidad | Pantalla y ViewModel | Contrato y método principal | Recurso de red | Láminas |
| --- | --- | --- | --- | --- | --- |
| HU01 | Consultar catálogo de álbumes | AlbumListFragment / AlbumListViewModel | AlbumRepository.getAlbums | GET /albums | 01, 02, 03, 06, 07 |
| HU02 | Consultar detalle de álbum | AlbumDetailFragment / AlbumDetailViewModel | AlbumRepository.getAlbum | GET /albums/{id} | 01, 02, 03, 06, 07 |
| HU03 | Consultar listado de artistas | ArtistListFragment / ArtistListViewModel | ArtistRepository.getArtists | GET /musicians + GET /bands | 01, 02, 04, 06, 07 |
| HU04 | Consultar detalle de artista | ArtistDetailFragment / ArtistDetailViewModel | ArtistRepository.getArtist | GET /musicians/{id} o GET /bands/{id} | 01, 02, 04, 06, 07 |
| HU05 | Consultar listado de coleccionistas | CollectorListFragment / CollectorListViewModel | CollectorRepository.getCollectors | GET /collectors | 01, 02, 05, 06, 07 |
| HU10 | Agregar artistas favoritos | ArtistDetailFragment / ArtistDetailViewModel | CollectorRepository.addFavoriteArtist | GET /collectors/{id}/performers + POST /collectors/{id}/musicians/{id} o POST /collectors/{id}/bands/{id} | 01, 02, 04, 05, 06, 07 |
| HU11 | Agregar álbum a coleccionista | AddCollectorAlbumBottomSheet / AddCollectorAlbumViewModel | CollectorRepository.addAlbum | GET y POST /collectors/{id}/albums/{id} | 01, 02, 05, 06, 07 |
| HU12 | Agregar músicos a una banda | AddBandMemberBottomSheet / AddBandMemberViewModel | ArtistRepository.getAvailableMusicians + ArtistRepository.addMusiciansToBand | GET /musicians + GET /bands/{id} + POST /bands/{id}/musicians/{id} | 01, 02, 04, 06, 07 |

En todas las filas, el acceso HTTP atraviesa la implementación del repositorio, NetworkServiceAdapter y VinilosApi.

## 5. Clases por funcionalidad

### 5.1 Álbumes - HU01 y HU02

![03. Clases de álbumes](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/images/arquitectura-sprint-2/03.png)

AlbumListFragment y AlbumDetailFragment mantienen referencias a sus ViewModels y observan el estado con `viewLifecycleOwner`. Los ViewModels heredan de `androidx.lifecycle.ViewModel`, reciben AlbumRepository y publican estados tipados para una lista o un álbum.

AlbumListViewModel administra búsqueda y género seleccionado. Precalcula claves de búsqueda sobre nombre, sello y artistas. El detalle recibe `albumId` mediante SavedStateHandle. AlbumRepositoryImpl conserva cachés separadas para el catálogo y los detalles. Una respuesta resumida del catálogo conserva su ámbito y el detalle consulta la información completa con pistas; `forceRefresh` permite omitir la caché. La propiedad `isCatalogCacheValid` y `refreshIfInvalidated()` coordinan la recarga del catálogo cuando este se invalida. `refreshFromCache()` del detalle reutiliza el método del repositorio, que puede consultar la red si no existe un dato almacenado.

### 5.2 Artistas - HU03 y HU04

![04. Clases de artistas](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/images/arquitectura-sprint-2/04.png)

ArtistListViewModel administra la consulta y ArtistType seleccionado. ArtistRepositoryImpl solicita músicos y bandas concurrentemente, combina ambas colecciones y las ordena por nombre. Las consultas utilizan los recursos `/musicians` y `/bands`.

El detalle requiere `artistId` y `artistType`; el tipo decide qué recurso se consulta. La clave de caché es el par `(ArtistType, Int)`, porque músicos y bandas pueden tener identificadores numéricos iguales. ArtistDetailFragment representa los álbumes y, para una banda, sus integrantes, mediante adaptadores específicos.

### 5.3 Coleccionistas - HU05

![05. Clases de coleccionistas](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/images/arquitectura-sprint-2/05.png)

CollectorListViewModel carga el listado y guarda la consulta en SavedStateHandle bajo `collectorQuery`. CollectorRepositoryImpl conserva una caché en memoria del listado.

La navegación existente conduce a CollectorDetailFragment y CollectorDetailViewModel. Este último obtiene `collectorId`, solicita `getCollectors(forceRefresh)` y selecciona el elemento con ese identificador. Si no lo encuentra, publica un error. La consulta de detalle reutiliza el listado. Collector contiene la identificación y los datos de contacto.

## 6. Modelo de dominio

![06. Modelo de dominio](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/images/arquitectura-sprint-2/06.png)

Album referencia cero o más Performer y Track. Su Genre es opcional y `releaseYear` es una propiedad derivada de `releaseDate`. Las fechas del modelo emplean LocalDate.

Artist es una clase sellada con las especializaciones Artist.Musician y Artist.Band. Ambas heredan los atributos comunes y la colección de álbumes. Band incorpora una colección de Musician. ArtistType identifica MUSICIAN o BAND. Performer representa la información reducida de un intérprete que llega dentro de un álbum; no hereda de Artist.

Collector contiene propiedades escalares de identificación y contacto.

## 7. Construcción de objetos y estado de pantalla

![07. Construcción y estado](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/images/arquitectura-sprint-2/07.png)

VinilosApplication crea AppContainer en `onCreate()`. AppContainer construye OkHttp, Retrofit, VinilosApi, NetworkServiceAdapter y las implementaciones de repositorio; expone estas últimas mediante sus interfaces.

ViewModelFactory implementa ViewModelProvider.Factory. Recibe los contratos de repositorio y ofrece un constructor auxiliar que los extrae de AppContainer. Su variante de `create` con CreationExtras produce SavedStateHandle para los ViewModels que lo requieren. Esta es inyección manual por constructor.

UiState es una interfaz sellada con cuatro variantes: Loading, Empty, Success<T> y Error. Error contiene un identificador de recurso de texto. Los ViewModels mantienen MutableLiveData internamente y exponen LiveData para observación.

ProfileViewModel permite compartir el perfil entre pantallas; ProfileRepositoryImpl usa SharedPreferences. La selección del perfil se conserva entre sesiones.

### Caché y actualización

Los repositorios conservan listados y detalles en memoria durante la ejecución. `forceRefresh` permite consultar de nuevo la API. Esta caché se pierde al finalizar el proceso y actualmente carece de expiración temporal y límite configurable de entradas.

## 8. Consulta y navegación del detalle

```mermaid
sequenceDiagram
    actor Usuario
    participant Vista as AlbumDetailFragment
    participant VM as AlbumDetailViewModel
    participant Repo as AlbumRepository
    participant Red as NetworkServiceAdapter
    Usuario->>Vista: Abrir álbum desde catálogo o artista
    Vista->>VM: albumId mediante SavedStateHandle
    VM->>Vista: UiState.Loading
    VM->>Repo: getAlbum(id)
    alt Detalle en caché
        Repo-->>VM: Album
    else Consulta al servidor
        Repo->>Red: getAlbum(id)
        Red-->>Repo: Album o AppError
        Repo-->>VM: Resultado
    end
    VM-->>Vista: Success o Error
    Usuario->>Vista: Cerrar / atrás
    Vista-->>Usuario: Pantalla de origen
```

El detalle tiene aspecto de sheet y desplazamiento vertical, siguiendo P03 del prototipo. Se implementa como Fragment para preservar la pila catálogo → álbum → artista y artista → álbum. Las fechas se interpretan como fecha de calendario, sin conversión horaria que altere el día.

## 9. Listado y selección de coleccionistas

`CollectorListFragment` presenta P06 mediante un `RecyclerView` con `ListAdapter`: iniciales, nombre, correo y acceso al coleccionista. Reutiliza el chip de perfil, los avatares y los estados de carga, vacío y error de la aplicación.

`CollectorListViewModel` filtra por nombre sin distinguir mayúsculas ni tildes. La consulta se guarda en `SavedStateHandle`; volver del detalle o recrear la pantalla conserva el filtro. Una respuesta vacía del servidor se diferencia de una búsqueda sin coincidencias. El reintento fuerza la consulta a red.

`CollectorRepository`, `NetworkServiceAdapter`, `CollectorDto` y `Collector` son los componentes compartidos con la selección de perfil. La caché mantiene la respuesta de `GET /collectors` en memoria; la búsqueda no realiza consultas adicionales.

```mermaid
sequenceDiagram
    actor Usuario
    participant Lista as CollectorListFragment
    participant VM as CollectorListViewModel
    participant Repo as CollectorRepository
    participant Red as NetworkServiceAdapter
    participant Detalle as CollectorDetailFragment
    participant VMDetalle as CollectorDetailViewModel
    Usuario->>Lista: Abrir Coleccionistas
    Lista->>VM: Observar estado
    VM->>Repo: getCollectors()
    alt Sin caché
        Repo->>Red: GET /collectors
        Red-->>Repo: List<Collector> o AppError
    end
    Repo-->>VM: Resultado
    VM-->>Lista: Contenido, vacío o error
    Usuario->>Lista: Buscar por nombre
    Lista->>VM: onQueryChanged(text)
    VM-->>Lista: Lista filtrada
    Usuario->>Lista: Seleccionar coleccionista
    Lista->>Detalle: collectorId
    Detalle->>VMDetalle: Observar estado del coleccionista
    VMDetalle->>Repo: getCollectors()
    Repo-->>VMDetalle: Listado de coleccionistas
    VMDetalle->>VMDetalle: Seleccionar collectorId
    VMDetalle-->>Detalle: Nombre y correo
    Usuario->>Detalle: Volver
    Detalle-->>Lista: Listado y búsqueda conservados
```

La navegación entrega `collectorId` a `CollectorDetailViewModel` mediante `SavedStateHandle`. El destino muestra nombre y correo y permite regresar al listado. Si el proceso perdió la caché, vuelve a consultar el listado y busca el mismo identificador; si ya no existe, muestra un error.
