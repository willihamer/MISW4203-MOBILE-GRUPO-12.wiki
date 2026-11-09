# Diseño de arquitectura — HU01 a HU05

Implementación Kotlin con Fragments/XML y Android Jetpack. El diseño comprende HU01 a HU04 y el listado de coleccionistas de HU05.

## Componentes

```mermaid
flowchart LR
    subgraph Android[Aplicación Android]
        UI[Fragments y layouts XML]
        VM[ViewModels y LiveData de UiState]
        REPO[Repositorios y cachés en memoria]
        SA[NetworkServiceAdapter]
        HTTP[VinilosApi / Retrofit / OkHttp]
        DI[AppContainer / ViewModelFactory]
        UI --> VM --> REPO --> SA --> HTTP
        DI -. inyecta .-> VM
        DI -. construye .-> REPO
    end
    HTTP -->|HTTPS / JSON| API[BackVynils en Cloud Run]
    API --> DB[(PostgreSQL)]
```

El Service Adapter convierte DTO a modelos, traduce fallas de red y HTTP a `AppError` y conserva la cancelación de corrutinas. Los repositorios ejecutan consultas fuera del hilo principal. Las vistas presentan carga, contenido y errores con reintento.

## Paquetes

```mermaid
flowchart TD
    UI[ui.album.list / ui.album.detail / ui.artist.list / ui.artist.detail / ui.collector.list / ui.collector.detail] --> COMMON[ui.common: UiState y utilidades]
    UI --> REPO[data.repository]
    REPO --> NETWORK[data.network]
    NETWORK --> DTO[data.network.dto]
    NETWORK --> MAP[data.network.mapper]
    MAP --> MODEL[data.model]
    UI --> MODEL
    DI[di: AppContainer] --> REPO
    DI --> NETWORK
```

`ui.profile` conserva la selección de visitante o coleccionista. `MainActivity` aloja el grafo de navegación; no implementa acceso a datos.

## Clases y responsabilidades

```mermaid
classDiagram
    AlbumListFragment --> AlbumListViewModel
    AlbumDetailFragment --> AlbumDetailViewModel
    ArtistListFragment --> ArtistListViewModel
    ArtistDetailFragment --> ArtistDetailViewModel
    CollectorListFragment --> CollectorListViewModel
    CollectorDetailFragment --> CollectorDetailViewModel
    CollectorListViewModel --> CollectorRepository
    CollectorDetailViewModel --> CollectorRepository
    CollectorRepository --> NetworkServiceAdapter
    NetworkServiceAdapter --> Collector
    AlbumListViewModel --> AlbumRepository
    AlbumDetailViewModel --> AlbumRepository
    ArtistListViewModel --> ArtistRepository
    ArtistDetailViewModel --> ArtistRepository
    AlbumRepository --> NetworkServiceAdapter
    ArtistRepository --> NetworkServiceAdapter
    NetworkServiceAdapter --> VinilosApi
    NetworkServiceAdapter --> Album
    NetworkServiceAdapter --> Artist
    Album "1" *-- "0..*" Track
    Album "1" *-- "0..*" Performer
    Artist <|-- Musician
    Artist <|-- Band
    Artist "1" --> "0..*" Album
    Band "1" --> "0..*" Musician
    class CollectorRepository {
        getCollectors(forceRefresh)
    }
    class CollectorListViewModel {
        state : LiveData~UiState~
        query : String
        load(forceRefresh)
        onQueryChanged(text)
    }
    class Collector {
        id : Int
        name : String
        telephone : String
        email : String
    }
    class AlbumRepository {
        getAlbums(forceRefresh)
        getAlbum(id, forceRefresh)
    }
    class ArtistRepository {
        getArtists(forceRefresh)
        getArtist(id, type, forceRefresh)
    }
    class AlbumDetailViewModel {
        state : LiveData~UiState~
        load(forceRefresh)
    }
    class Track {
        id : Int
        name : String
        duration : String
    }
```

Los tipos concretos de artista son `Artist.Musician` y `Artist.Band`. `Performer` representa la referencia incluida por el backend en un álbum. Los detalles de álbum se almacenan por id en una caché separada del catálogo: una respuesta resumida nunca sustituye la consulta completa con tracks. Los detalles de artistas se almacenan por tipo e id.

## Trazabilidad

| HU | Vista / ViewModel | Repositorio | API |
| --- | --- | --- | --- |
| HU01 | AlbumListFragment / AlbumListViewModel | AlbumRepository | GET /albums |
| HU02 | AlbumDetailFragment / AlbumDetailViewModel | AlbumRepository | GET /albums/{id} |
| HU03 | ArtistListFragment / ArtistListViewModel | ArtistRepository | GET /musicians y GET /bands |
| HU04 | ArtistDetailFragment / ArtistDetailViewModel | ArtistRepository | GET /musicians/{id} o GET /bands/{id} |
| HU05 | CollectorListFragment / CollectorListViewModel | CollectorRepository | GET /collectors |

## Consulta y navegación del detalle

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


## Listado y selección de coleccionistas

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
    Detalle->>Repo: Consultar coleccionista por id en el listado
    Repo-->>Detalle: Nombre y correo
    Usuario->>Detalle: Volver
    Detalle-->>Lista: Listado y búsqueda conservados
```

La navegación entrega `collectorId` a `CollectorDetailViewModel` mediante `SavedStateHandle`. El destino muestra nombre y correo y permite regresar al listado. Si el proceso perdió la caché, vuelve a consultar el listado y busca el mismo identificador; si ya no existe, muestra un error.

Volver a [arquitectura del Sprint 1](Sprint-1#arquitectura) · [arquitectura del Sprint 2](Sprint-2#arquitectura).
