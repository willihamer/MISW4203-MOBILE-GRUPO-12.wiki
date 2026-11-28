# Diseño de arquitectura

Vinilos utiliza Kotlin, Fragments, layouts XML y componentes de Android Jetpack. La arquitectura combina MVVM, Repository y Service Adapter para organizar la presentación, el estado de pantalla y el acceso a datos.

## 1. Alcance

El diseño comprende HU01-HU12: catálogo, detalle, creación, tracks y comentarios de álbumes; listado y detalle de artistas e integrantes de una banda; listado y detalle de coleccionistas, artistas favoritos y álbumes de su colección. Incluye las vistas de componentes, paquetes y clases, así como la construcción de objetos y el manejo del estado de pantalla.

## 2. Vista de componentes

![Diagrama de componentes](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/images/arquitectura-sprint-3/01.png)

La capa UI reúne los Fragments, los BottomSheets, los layouts XML y los ViewModels. Las vistas capturan las acciones del usuario y observan el estado publicado mediante LiveData. Los ViewModels gestionan las consultas, los formularios y el estado de cada pantalla. La capa de datos agrupa los repositorios, los modelos y el acceso a la API REST. Las vistas presentan estados de carga, contenido y error con reintento.

Los ViewModels requieren los contratos AlbumRepository, ArtistRepository, CollectorRepository y ProfileRepository, proporcionados por sus implementaciones. Los repositorios de datos mantienen una caché en memoria y utilizan NetworkServiceAdapter para consultar la red; ProfileRepositoryImpl conserva el perfil activo en SharedPreferences. El adaptador transforma DTO en modelos y traduce los errores; requiere VinilosApi, cuya implementación genera Retrofit para comunicarse con BackVynils. El adaptador conserva la cancelación de corrutinas y los repositorios ejecutan las consultas fuera del hilo principal.

## 3. Vista de paquetes

![02. Paquetes UML](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/images/arquitectura-sprint-3/02.png)

El espacio de nombres base es `co.edu.uniandes.vinilos`. `MainActivity` aloja el grafo de navegación y `ui.profile` conserva la selección de visitante o coleccionista.

| Paquete | Contenido representativo |
| --- | --- |
| `ui` | `album.list/detail/create/track/comment/collection`, `artist.list/detail/member`, `collector.list/detail`, `common`, `profile` |
| `di` | AppContainer |
| `data.repository` | Interfaces de repositorio e implementaciones |
| `data.model` | Album, NewAlbum, Track, NewTrack, Comment, NewComment, Performer, Genre, RecordLabel, Artist, ArtistType, Collector, CollectorDetail, CollectorAlbum, CollectorAlbumStatus, NewCollectorAlbum y Profile |
| `data.network` | VinilosApi, NetworkServiceAdapter, AppError y NetworkIdlingResource |
| `data.network.dto` | Clases de transferencia para los recursos de la API, incluidas las solicitudes de creación |
| `data.network.mapper` | Funciones de conversión DTO → modelo y modelo → solicitud |

Las dependencias corresponden a las importaciones entre paquetes. Por ejemplo, `ui → data.network` representa el uso de AppError; `ui → di`, el acceso a AppContainer; y `data.network → data.network.mapper`, la conversión de DTO a modelos. Los subpaquetes de UI se agrupan por funcionalidad para facilitar la lectura.

Dentro de UI, las funcionalidades utilizan `ui.common`, mientras ViewModelFactory conoce sus ViewModels. Esta colaboración genera dependencias en ambos sentidos entre esos subpaquetes.

## 4. Cobertura de historias de usuario

| HU | Funcionalidad | Pantalla y ViewModel | Contrato y método principal | Recurso de red | Láminas |
| --- | --- | --- | --- | --- | --- |
| HU01 | Consultar catálogo de álbumes | AlbumListFragment / AlbumListViewModel | AlbumRepository.getAlbums | GET /albums | 01, 02, 03, 09, 10 |
| HU02 | Consultar detalle de álbum | AlbumDetailFragment / AlbumDetailViewModel | AlbumRepository.getAlbum | GET /albums/{id} | 01, 02, 03, 09, 10 |
| HU03 | Consultar listado de artistas | ArtistListFragment / ArtistListViewModel | ArtistRepository.getArtists | GET /musicians + GET /bands | 01, 02, 04, 09, 10 |
| HU04 | Consultar detalle de artista | ArtistDetailFragment / ArtistDetailViewModel | ArtistRepository.getArtist | GET /musicians/{id} o GET /bands/{id} | 01, 02, 04, 09, 10 |
| HU05 | Consultar listado de coleccionistas | CollectorListFragment / CollectorListViewModel | CollectorRepository.getCollectors | GET /collectors | 01, 02, 05, 09, 10 |
| HU06 | Consultar detalle de coleccionista | CollectorDetailFragment / CollectorDetailViewModel | CollectorRepository.getCollector | GET /collectors/{id} + GET /collectors/{id}/albums | 01, 02, 05, 09, 10 |
| HU07 | Crear un álbum | CreateAlbumFragment / CreateAlbumViewModel | AlbumRepository.createAlbum | POST /albums | 01, 02, 06, 09, 10 |
| HU08 | Asociar tracks a un álbum | AddTrackBottomSheet / AddTrackViewModel | AlbumRepository.addTrack | POST /albums/{id}/tracks | 01, 02, 06, 09, 10 |
| HU09 | Comentar un álbum | AddCommentBottomSheet / AddCommentViewModel | AlbumRepository.addComment | POST /albums/{id}/comments | 01, 02, 06, 09, 10 |
| HU10 | Agregar artistas favoritos | ArtistDetailFragment / ArtistDetailViewModel | CollectorRepository.addFavoriteArtist | GET /collectors/{id}/performers + POST /collectors/{id}/musicians/{id} o POST /collectors/{id}/bands/{id} | 01, 02, 07, 09, 10 |
| HU11 | Agregar álbum a coleccionista | AddCollectorAlbumBottomSheet / AddCollectorAlbumViewModel | CollectorRepository.addAlbum | GET y POST /collectors/{id}/albums/{id} | 01, 02, 07, 09, 10 |
| HU12 | Agregar músicos a una banda | AddBandMemberBottomSheet / AddBandMemberViewModel | ArtistRepository.getAvailableMusicians + ArtistRepository.addMusiciansToBand | GET /musicians + GET /bands/{id} + POST /bands/{id}/musicians/{id} | 01, 02, 08, 09, 10 |

En todas las filas, el acceso HTTP atraviesa la implementación del repositorio, NetworkServiceAdapter y VinilosApi. La lámina 11 del documento en Lucid resume la notación, las decisiones y la versión del código representada.

## 5. Clases por funcionalidad

### 5.1 Álbumes - HU01 y HU02

![03. Clases de álbumes](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/images/arquitectura-sprint-3/03.png)

AlbumListFragment y AlbumDetailFragment mantienen referencias a sus ViewModels y observan el estado con `viewLifecycleOwner`. Los ViewModels heredan de `androidx.lifecycle.ViewModel`, reciben AlbumRepository y publican estados tipados para una lista o un álbum.

AlbumListViewModel administra búsqueda y género seleccionado. Precalcula claves de búsqueda sobre nombre, sello y artistas. El detalle recibe `albumId` mediante SavedStateHandle. AlbumRepositoryImpl conserva cachés separadas para el catálogo y los detalles. Una respuesta resumida del catálogo conserva su ámbito y el detalle consulta la información completa con pistas; `forceRefresh` permite omitir la caché. La propiedad `isCatalogCacheValid` y `refreshIfInvalidated()` coordinan la recarga del catálogo cuando este se invalida. `refreshFromCache()` del detalle reutiliza el método del repositorio, que puede consultar la red si no existe un dato almacenado.

### 5.2 Artistas - HU03 y HU04

![04. Clases de artistas](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/images/arquitectura-sprint-3/04.png)

ArtistListViewModel administra la consulta y ArtistType seleccionado. ArtistRepositoryImpl solicita músicos y bandas concurrentemente, combina ambas colecciones y las ordena por nombre. Las consultas utilizan los recursos `/musicians` y `/bands`.

El detalle requiere `artistId` y `artistType`; el tipo decide qué recurso se consulta. La clave de caché es el par `(ArtistType, Int)`, porque músicos y bandas pueden tener identificadores numéricos iguales. ArtistDetailFragment representa los álbumes y, para una banda, sus integrantes, mediante adaptadores específicos.

### 5.3 Coleccionistas - HU05 y HU06

![05. Clases de coleccionistas](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/images/arquitectura-sprint-3/05.png)

CollectorListViewModel carga el listado y guarda la consulta en SavedStateHandle bajo `collectorQuery`. CollectorRepositoryImpl conserva una caché en memoria del listado.

CollectorDetailViewModel obtiene `collectorId` mediante SavedStateHandle y solicita `getCollector(id, forceRefresh)`. CollectorRepositoryImpl consulta en paralelo `GET /collectors/{id}` y `GET /collectors/{id}/albums` y los combina en CollectorDetail, que reúne los datos de contacto, los artistas favoritos y los álbumes de la colección con su precio y estado. `refreshFromCache()` vuelve a leer el detalle que ya tiene el repositorio, sin estado de carga; al regresar a la pantalla muestra, por ejemplo, el álbum que el coleccionista acaba de agregar en HU11.

### 5.4 Escritura de álbumes - HU07, HU08 y HU09

![06. Clases de escritura de álbumes](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/images/arquitectura-sprint-3/06.png)

CreateAlbumFragment, AddTrackBottomSheet y AddCommentBottomSheet siguen el mismo patrón de formulario. Cada ViewModel publica `formState`, con los valores y errores de cada campo, y `saveState`, una interfaz sellada con los estados Idle, Saving, Success y Error. `submit()` valida los campos en el ViewModel y solo entonces llama al repositorio, de modo que la vista se limita a mostrar errores y resultados.

CreateAlbumViewModel exige nombre, portada con URL válida, fecha de lanzamiento, género, sello y descripción; Genre y RecordLabel son valores cerrados del backend. AddTrackViewModel valida la duración con formato m:ss o mm:ss y la normaliza a mm:ss antes de enviarla. AddCommentViewModel exige una descripción y una calificación de 1 a 5, y toma el coleccionista activo de ProfileRepository porque el backend asocia cada comentario a un coleccionista.

AlbumRepository expone `createAlbum`, `addTrack` y `addComment`. AlbumRepositoryImpl delega en NetworkServiceAdapter, que convierte NewAlbum, NewTrack y NewComment en las solicitudes `CreateAlbumRequestDto`, `CreateTrackRequestDto` y `CreateCommentRequestDto`.

### 5.5 Colección y favoritos - HU10 y HU11

![07. Clases de colección y favoritos](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/images/arquitectura-sprint-3/07.png)

ArtistDetailViewModel agrega a la consulta de HU04 la opción de favorito. `favoriteState` toma los valores Hidden en modo visitante, Checking, NotFavorite, Saving y Favorite. Para un coleccionista, CollectorRepository consulta `isFavoriteArtist` a partir de `GET /collectors/{id}/performers`; `addFavoriteArtist` usa el recurso de músicos o de bandas según ArtistType. Si el artista ya era favorito, el estado pasa a Favorite y se informa que ya estaba agregado, en lugar de tratarlo como un error.

AddCollectorAlbumViewModel valida un precio positivo y un estado de CollectorAlbumStatus (ACTIVE o INACTIVE). Antes de agregar, CollectorRepositoryImpl comprueba si el álbum ya está en la colección con `GET /collectors/{id}/albums/{id}` y, en ese caso, publica AlreadyInCollection. Ambos ViewModels toman el coleccionista activo de ProfileRepository.

### 5.6 Bandas - HU12

![08. Clases de bandas](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/images/arquitectura-sprint-3/08.png)

AddBandMemberViewModel carga los músicos disponibles, filtra por nombre, mantiene la selección en `selected` y publica `saveState`. `getAvailableMusicians` consulta en paralelo la banda y el listado de artistas, y excluye a los integrantes actuales. `addMusiciansToBand` envía una solicitud `POST /bands/{id}/musicians/{id}` por músico, en paralelo. Al terminar descarta las bandas en caché, porque en el backend un músico pertenece a una sola banda, y devuelve la banda actualizada.

## 6. Modelo de dominio

![09. Modelo de dominio](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/images/arquitectura-sprint-3/09.png)

Album referencia cero o más Performer, Track y Comment. Su Genre es opcional y `releaseYear` es una propiedad derivada de `releaseDate`. Las fechas del modelo emplean LocalDate.

Artist es una clase sellada con las especializaciones Artist.Musician y Artist.Band. Ambas heredan los atributos comunes y la colección de álbumes. Band incorpora una colección de Musician. ArtistType identifica MUSICIAN o BAND. Performer representa la información reducida de un intérprete que llega dentro de un álbum; no hereda de Artist.

Collector contiene propiedades escalares de identificación y contacto. CollectorDetail agrega los artistas favoritos y los álbumes de la colección; cada CollectorAlbum referencia un Album con el precio y el estado registrados. RecordLabel y CollectorAlbumStatus son enumeraciones con el valor que espera el backend. Los modelos de solicitud NewAlbum, NewTrack, NewComment y NewCollectorAlbum se omiten del diagrama.

## 7. Construcción de objetos y estado de pantalla

![10. Construcción y estado](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/images/arquitectura-sprint-3/10.png)

VinilosApplication crea AppContainer en `onCreate()`. AppContainer construye OkHttp, Retrofit, VinilosApi, NetworkServiceAdapter y las implementaciones de repositorio; expone estas últimas mediante sus interfaces.

ViewModelFactory implementa ViewModelProvider.Factory. Recibe los contratos de repositorio y ofrece un constructor auxiliar que los extrae de AppContainer. Su variante de `create` con CreationExtras produce SavedStateHandle para los ViewModels que lo requieren. Esta es inyección manual por constructor.

UiState es una interfaz sellada con cuatro variantes: Loading, Empty, Success<T> y Error. Error contiene un identificador de recurso de texto. Los formularios usan además su propio estado sellado de guardado. Los ViewModels mantienen MutableLiveData internamente y exponen LiveData para observación.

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

## 9. Listado y detalle de coleccionistas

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
    VMDetalle->>Repo: getCollector(collectorId)
    par Datos del coleccionista
        Repo->>Red: GET /collectors/{id}
    and Álbumes de la colección
        Repo->>Red: GET /collectors/{id}/albums
    end
    Red-->>Repo: CollectorDetail o AppError
    Repo-->>VMDetalle: Resultado
    VMDetalle-->>Detalle: Contacto, favoritos y colección
    Usuario->>Detalle: Volver
    Detalle-->>Lista: Listado y búsqueda conservados
```

La navegación entrega `collectorId` a `CollectorDetailViewModel` mediante `SavedStateHandle`. El destino muestra los datos de contacto, los artistas favoritos y los álbumes de la colección, y permite regresar al listado. Si la consulta falla, publica un error; un coleccionista inexistente (404) tiene su propio mensaje.
