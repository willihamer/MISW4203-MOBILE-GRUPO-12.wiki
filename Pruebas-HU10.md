# Pruebas de HU10 — Agregar artistas favoritos

## Alcance

Se verifica el botón de favorito de **P05 Detalle de músico** y **P05b Detalle de banda** en modo coleccionista:

- el botón solo está disponible para el perfil coleccionista;
- al abrir el detalle se consulta si el artista ya es favorito;
- el registro usa `POST /collectors/{collectorId}/musicians/{musicianId}` para un músico y `POST /collectors/{collectorId}/bands/{bandId}` para una banda;
- el artista aparece entre los favoritos del coleccionista (HU06);
- no se agregan duplicados;
- ante un error se puede reintentar.

BackVynils no rechaza favoritos repetidos en estos `POST`. Por eso `CollectorRepositoryImpl.addFavoriteArtist` verifica antes del envío si el artista ya es favorito, primero en el detalle del coleccionista en caché y, si no está ahí, mediante `GET /collectors/{collectorId}/performers`. Si ya lo es, informa que ya está en los favoritos y no envía el `POST`. Los músicos y las bandas comparten una misma tabla de artistas en BackVynils, así que sus identificadores no se repiten y basta compararlos por id.

Las pruebas de interfaz usan `MockWebServer` dentro del emulador para controlar las respuestas HTTP sin alterar el backend compartido.

## Inventario Espresso

Archivo: `app/src/androidTest/java/co/edu/uniandes/vinilos/HU10AddFavoriteArtistTest.kt`.

| ID | Escenario | Método |
| --- | --- | --- |
| PE-HU10-01 | El botón de favorito no se muestra en modo visitante | `visitanteNoVeLaOpcion` |
| PE-HU10-02 | Agregar un músico con `POST /collectors/{id}/musicians/{id}`; el corazón queda relleno y aparece la confirmación | `agregaUnMusicoAFavoritos` |
| PE-HU10-03 | Agregar una banda con `POST /collectors/{id}/bands/{id}` | `agregaUnaBandaAFavoritos` |
| PE-HU10-04 | Informar si el artista ya es favorito sin enviar el `POST` | `indicaSiYaEsFavoritoYNoLoVuelveAAgregar` |
| PE-HU10-05 | El artista agregado aparece entre los favoritos del detalle del coleccionista (HU06) | `elFavoritoApareceEnElDetalleDelColeccionista` |
| PE-HU10-06 | Ante un error HTTP 500, dejar el corazón en contorno y permitir reintentar | `unErrorDelServidorPermiteReintentar` |

Los criterios de aceptación del backlog se cubren así:

| Criterio | Casos |
| --- | --- |
| Funciona para músicos y para bandas | PE-HU10-02 y PE-HU10-03 |
| El artista aparece en los favoritos del coleccionista (HU06) | PE-HU10-05 |
| Si ya es favorito, se indica y no se vuelve a agregar | PE-HU10-04 |
| Solo en modo coleccionista | PE-HU10-01 |

## Accesibilidad

El botón sigue los criterios de la [revisión de accesibilidad del Sprint 3](Accesibilidad-Sprint-3):

- Usa el estilo `Widget.Vinilos.IconButton`, con un área táctil de 48 dp.
- TalkBack lee la acción en la descripción («Agregar a mis favoritos», «Está en mis favoritos», «Agregando a mis favoritos…») y el estado aparte («Favorito» o «No favorito»).
- La confirmación y los errores se muestran en un Snackbar, que TalkBack anuncia.
- El corazón activo usa `vn_tertiary` (`#EC4899`), con un contraste mayor que 3:1 sobre el fondo oscuro.

Las pruebas Espresso localizan el botón por su descripción, así que también comprueban que cada estado tenga su texto para TalkBack.

## Pruebas unitarias

- **`ArtistDetailViewModelTest`** (doce casos) cubre:
  - el botón oculto y sin consultas de red en modo visitante;
  - el estado inicial de favorito o no favorito;
  - el agregado de un músico y de una banda con su endpoint;
  - el aviso de duplicado en caché y el detectado en el servidor antes del `POST`;
  - el error del servidor con reintento y el error sin conexión;
  - la falla de la consulta inicial;
  - que no se envíe nada si el artista no cargó;
  - la limpieza del mensaje después de mostrarse.
- **`CollectorRepositoryTest`** (siete casos) verifica:
  - que `isFavoriteArtist` responda desde la caché o consulte solo los favoritos;
  - que `addFavoriteArtist` use el endpoint de músicos o el de bandas y anexe el artista a los favoritos en caché;
  - que detecte duplicados en caché y en el servidor, y en el segundo caso corrija la caché;
  - que no altere la caché si el `POST` falla.
- **`NetworkServiceAdapterTest`** (tres casos) verifica:
  - la conversión de los favoritos con su tipo de artista;
  - la selección del endpoint según el tipo;
  - la traducción de las fallas a `AppError`.

## Ejecución

```powershell
.\gradlew.bat assembleDebug testDebugUnitTest lintDebug assembleDebugAndroidTest
.\gradlew.bat connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.class=co.edu.uniandes.vinilos.HU10AddFavoriteArtistTest"
```

## Mejora futura: quitar un artista de los favoritos

Durante las pruebas del 27 de noviembre se observó que un artista marcado como favorito no se puede quitar de los favoritos. No es un defecto. Los criterios de aceptación de la HU10 en el [backlog](Backlog-de-Producto) cubren solo agregar el favorito, y si el artista ya lo es piden indicarlo sin agregarlo otra vez (PE-HU10-04). Por eso no se registró como issue `bug`.

Queda como mejora para una versión futura. BackVynils ya expone `DELETE /collectors/{id}/musicians/{id}` y `DELETE /collectors/{id}/bands/{id}`, así que bastaría con:
- dos servicios `DELETE` en `VinilosApi` y `NetworkServiceAdapter`;
- `removeFavoriteArtist` en `CollectorRepository`, que también quite el artista de los favoritos en caché;
- un botón que alterne el estado de favorito en el detalle del artista.
