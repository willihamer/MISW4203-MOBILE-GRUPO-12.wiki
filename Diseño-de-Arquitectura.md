# Diseño de arquitectura

Vinilos utiliza Kotlin, Fragments, layouts XML y componentes de Android Jetpack. La arquitectura combina MVVM, Repository y Service Adapter para organizar la presentación, el estado de pantalla y el acceso a datos.

## 1. Alcance

El diseño comprende HU01–HU05: catálogo y detalle de álbumes, listado y detalle de artistas y listado de coleccionistas. Incluye las vistas de componentes, paquetes y clases, así como la construcción de objetos y el manejo del estado de pantalla.

## 2. Notación y reglas de lectura

Se emplea la notación de [OMG UML 2.5.1](https://www.omg.org/spec/UML/2.5.1/). Esta tabla resume los símbolos usados:

| Elemento | Representación y significado |
| --- | --- |
| Componente | Rectángulo con icono UML; unidad modular con responsabilidad definida. |
| Paquete | Rectángulo con pestaña; agrupa elementos por espacio de nombres. |
| Clase | Compartimentos de nombre, atributos y operaciones. |
| Interfaz en clases | Clasificador marcado `«interface»`; especifica un contrato. |
| Interfaz proporcionada | Círculo conectado al componente que implementa el contrato. |
| Interfaz requerida | Semicírculo conectado al componente que necesita el contrato. |
| Ensamblaje de interfaces | Unión del círculo y el semicírculo mediante conexión continua; muestra que el contrato requerido se satisface. Conexión sin punta de flecha. |
| Dependencia | Línea discontinua y flecha abierta del cliente al proveedor. |
| Asociación navegable | Línea continua y flecha abierta hacia el objeto referenciado. |
| Generalización | Línea continua y triángulo hueco hacia la superclase. |
| Realización | Línea discontinua y triángulo hueco hacia la interfaz implementada. |
| Multiplicidad | `1`: uno; `0..1`: opcional; `0..*`: colección posiblemente vacía. |
| Miembro | `+` público; `−` privado; `/` propiedad derivada. |
| Comentario | Nota con esquina doblada; enlace discontinuo sin flecha. |

**Convenciones del proyecto.** Los tipos conservan la sintaxis Kotlin para que puedan compararse con el código: `List<T>`, `LiveData<T>` y `T?`. Las anotaciones entre llaves, como `{sealed}`, `{data class}`, `{data object}` y `{suspend}`, expresan características de Kotlin. Los colores ayudan a distinguir responsabilidades y no añaden semántica UML.

Las flechas expresan relaciones estructurales. Las multiplicidades indican cuántos objetos pueden referenciarse en el extremo de destino.

## 3. Vista de componentes

![Diagrama de componentes](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/images/arquitectura-sprint-2/01.png)

La capa UI reúne los Fragments, los layouts XML y los ViewModels. Los Fragments capturan las acciones del usuario y observan el estado publicado mediante LiveData. Los ViewModels gestionan las consultas y el estado de cada pantalla. La capa de datos agrupa los repositorios, los modelos y el acceso a la API REST.

Los ViewModels requieren los contratos AlbumRepository, ArtistRepository y CollectorRepository, proporcionados por sus implementaciones. Los repositorios mantienen una caché en memoria y utilizan NetworkServiceAdapter para consultar la red. El adaptador transforma DTO en modelos y traduce los errores; requiere VinilosApi, cuya implementación genera Retrofit para comunicarse con BackVynils.

**Notación.** El rectángulo con icono representa un componente. El círculo indica una interfaz proporcionada y el semicírculo una interfaz requerida; su unión representa un ensamblaje. Las flechas discontinuas señalan dependencias del componente que utiliza al que proporciona la funcionalidad.

## 4. Vista de paquetes

![02. Paquetes UML](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/images/arquitectura-sprint-2/02.png)

El espacio de nombres base es `co.edu.uniandes.vinilos`.

| Paquete | Contenido representativo |
| --- | --- |
| `ui` | `album.list/detail/create/track`, `artist.list/detail`, `collector.list/detail`, `common`, `profile` |
| `di` | AppContainer |
| `data.repository` | Interfaces de repositorio e implementaciones |
| `data.model` | Album, Artist, Collector, Track, Performer, Genre, ArtistType y Profile |
| `data.network` | VinilosApi, NetworkServiceAdapter, AppError y NetworkIdlingResource |
| `data.network.dto` | Clases de transferencia para los recursos de la API |
| `data.network.mapper` | Funciones de conversión DTO → modelo |

Las dependencias corresponden a las importaciones entre paquetes. Por ejemplo, `ui → data.network` representa el uso de AppError; `ui → di`, el acceso a AppContainer; y `data.network → data.network.mapper`, la conversión de DTO a modelos. Los subpaquetes de UI se agrupan por funcionalidad para facilitar la lectura.

Dentro de UI, las funcionalidades utilizan `ui.common`, mientras ViewModelFactory conoce sus ViewModels. Esta colaboración genera dependencias en ambos sentidos entre esos subpaquetes.

## 5. Cobertura de historias de usuario

| HU | Funcionalidad | Pantalla y ViewModel | Contrato y método principal | Recurso de red | Láminas |
| --- | --- | --- | --- | --- | --- |
| HU01 | Consultar catálogo de álbumes | AlbumListFragment / AlbumListViewModel | AlbumRepository.getAlbums | GET /albums | 01, 02, 03, 06, 07 |
| HU02 | Consultar detalle de álbum | AlbumDetailFragment / AlbumDetailViewModel | AlbumRepository.getAlbum | GET /albums/{id} | 01, 02, 03, 06, 07 |
| HU03 | Consultar listado de artistas | ArtistListFragment / ArtistListViewModel | ArtistRepository.getArtists | GET /musicians + GET /bands | 01, 02, 04, 06, 07 |
| HU04 | Consultar detalle de artista | ArtistDetailFragment / ArtistDetailViewModel | ArtistRepository.getArtist | GET /musicians/{id} o GET /bands/{id} | 01, 02, 04, 06, 07 |
| HU05 | Consultar listado de coleccionistas | CollectorListFragment / CollectorListViewModel | CollectorRepository.getCollectors | GET /collectors | 01, 02, 05, 06, 07 |

En todas las filas, el acceso HTTP atraviesa la implementación del repositorio, NetworkServiceAdapter y VinilosApi.

## 6. Clases por funcionalidad

### 6.1 Álbumes — HU01 y HU02

![03. Clases de álbumes](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/images/arquitectura-sprint-2/03.png)

AlbumListFragment y AlbumDetailFragment mantienen referencias a sus ViewModels y observan el estado con `viewLifecycleOwner`. Los ViewModels heredan de `androidx.lifecycle.ViewModel`, reciben AlbumRepository y publican estados tipados para una lista o un álbum.

AlbumListViewModel administra búsqueda y género seleccionado. Precalcula claves de búsqueda sobre nombre, sello y artistas. El detalle recibe `albumId` mediante SavedStateHandle. AlbumRepositoryImpl conserva cachés separadas para el catálogo y los detalles; `forceRefresh` permite omitir la caché. La propiedad `isCatalogCacheValid` y `refreshIfInvalidated()` coordinan la recarga del catálogo cuando este se invalida. `refreshFromCache()` del detalle reutiliza el método del repositorio, que puede consultar la red si no existe un dato almacenado.

Las asociaciones apuntan a las referencias que conserva cada instancia: Fragment → ViewModel, ViewModel → contrato, implementación → adaptador, adaptador → API. La realización conecta AlbumRepositoryImpl con AlbumRepository.

### 6.2 Artistas — HU03 y HU04

![04. Clases de artistas](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/images/arquitectura-sprint-2/04.png)

ArtistListViewModel administra la consulta y ArtistType seleccionado. ArtistRepositoryImpl solicita músicos y bandas concurrentemente, combina ambas colecciones y las ordena por nombre. Las consultas utilizan los recursos `/musicians` y `/bands`.

El detalle requiere `artistId` y `artistType`; el tipo decide qué recurso se consulta. La clave de caché es el par `(ArtistType, Int)`, porque músicos y bandas pueden tener identificadores numéricos iguales. ArtistDetailFragment representa los álbumes y, para una banda, sus integrantes, mediante adaptadores específicos.

### 6.3 Coleccionistas — HU05

![05. Clases de coleccionistas](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/images/arquitectura-sprint-2/05.png)

CollectorListViewModel carga el listado y guarda la consulta en SavedStateHandle bajo `collectorQuery`. CollectorRepositoryImpl conserva una caché en memoria del listado.

La navegación existente conduce a CollectorDetailFragment y CollectorDetailViewModel. Este último obtiene `collectorId`, solicita `getCollectors(forceRefresh)` y selecciona el elemento con ese identificador. Si no lo encuentra, publica un error. La consulta de detalle reutiliza el listado. Collector contiene la identificación y los datos de contacto.

Las tres vistas omiten constructores sintéticos, accesores generados, callbacks de Android y métodos ajenos al alcance. Los tipos de los atributos y las operaciones seleccionadas se conservan; las asociaciones explican las referencias principales.

## 7. Modelo de dominio

![06. Modelo de dominio](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/images/arquitectura-sprint-2/06.png)

Album referencia cero o más Performer y Track. Su Genre es opcional y `releaseYear` es una propiedad derivada de `releaseDate`. Las fechas del modelo emplean LocalDate.

Artist es una clase sellada con las especializaciones Artist.Musician y Artist.Band. Ambas heredan los atributos comunes y la colección de álbumes. Band incorpora una colección de Musician. ArtistType identifica MUSICIAN o BAND. Performer representa la información reducida de un intérprete que llega dentro de un álbum; no hereda de Artist.

Las listas justifican multiplicidad `0..*` en el destino y los tipos anulables justifican `0..1`. Collector contiene propiedades escalares de identificación y contacto.

## 8. Construcción de objetos y estado de pantalla

![07. Construcción y estado](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/images/arquitectura-sprint-2/07.png)

VinilosApplication crea AppContainer en `onCreate()`. AppContainer construye OkHttp, Retrofit, VinilosApi, NetworkServiceAdapter y las implementaciones de repositorio; expone estas últimas mediante sus interfaces.

ViewModelFactory implementa ViewModelProvider.Factory. Recibe los contratos de repositorio y ofrece un constructor auxiliar que los extrae de AppContainer. Su variante de `create` con CreationExtras produce SavedStateHandle para los ViewModels que lo requieren. Esta es inyección manual por constructor.

UiState es una interfaz sellada con cuatro variantes: Loading, Empty, Success<T> y Error. Error contiene un identificador de recurso de texto. Los ViewModels mantienen MutableLiveData internamente y exponen LiveData para observación. Las variantes realizan la interfaz; la lámina utiliza triángulos huecos con líneas discontinuas.

ProfileViewModel permite compartir el perfil entre pantallas; ProfileRepositoryImpl usa SharedPreferences. La selección del perfil se conserva entre sesiones.

### Caché y actualización

Los repositorios conservan listados y detalles en memoria durante la ejecución. `forceRefresh` permite consultar de nuevo la API. Esta caché se pierde al finalizar el proceso y actualmente carece de expiración temporal y límite configurable de entradas.

## 9. Referencias

- [Diagramas editables en Lucidchart](https://lucid.app/lucidchart/8d85b7f2-3270-4d79-9b3e-0573fef96ecd/edit).
- [Trazabilidad de arquitectura y enlaces al código](Trazabilidad-de-Arquitectura).
- [OMG UML 2.5.1](https://www.omg.org/spec/UML/2.5.1/).
- [Guía de arquitectura de aplicaciones Android](https://developer.android.com/jetpack/guide?hl=es-419).
- [MVVM, Repository y Service Adapter](https://thesoftwaredesignlab.github.io/SE4MACodelabs/repository-service-adapter-kotlin/index.html#0).
