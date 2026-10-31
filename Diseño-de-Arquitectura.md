# Diseño de arquitectura — HU01 a HU04

Implementación Kotlin con Fragments/XML y Android Jetpack. El diseño corresponde a la implementación evaluada de HU01 a HU04. Su integración requiere la revisión del equipo.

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
    UI[ui.album.list / ui.album.detail / ui.artist.list / ui.artist.detail] --> COMMON[ui.common: UiState y utilidades]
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


Volver a [arquitectura del Sprint 1](Sprint-1#arquitectura) · [arquitectura del Sprint 2](Sprint-2#arquitectura).
