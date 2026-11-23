# Pruebas de HU11 — Agregar álbum a coleccionista

## Alcance

Se verifica el formulario **P11 Agregar a mi colección** que se abre desde el detalle del álbum en modo coleccionista: disponibilidad exclusiva para el perfil coleccionista, obligatoriedad del precio y del estado (`Activo` o `Inactivo`), validación de que el precio sea un número mayor que cero, registro contra `POST /collectors/{collectorId}/albums/{albumId}`, aparición del álbum en la colección del coleccionista (HU06), prevención de duplicados, conservación del borrador ante error o recreación y cancelación sin escritura.

Como BackVynils no rechaza asociaciones repetidas en `POST /collectors/{collectorId}/albums/{albumId}`, `CollectorRepositoryImpl.addAlbum` verifica antes del envío si el álbum ya figura en la colección en caché o mediante `GET /collectors/{collectorId}/albums/{albumId}` y, en ese caso, informa que ya está en la colección sin enviar el `POST`. Las pruebas de interfaz usan `MockWebServer` dentro del emulador para controlar las respuestas HTTP sin alterar el backend compartido.

## Inventario Espresso

Archivo: `app/src/androidTest/java/co/edu/uniandes/vinilos/HU11AddCollectorAlbumTest.kt`.

| ID | Escenario | Método |
| --- | --- | --- |
| PE-HU11-01 | La opción «Mi colección» no se muestra en modo visitante | `visitanteNoVeLaOpcion` |
| PE-HU11-02 | Exigir precio y estado obligatorios sin enviar solicitud | `exigePrecioYEstadoSinEnviarSolicitud` |
| PE-HU11-03 | Rechazar un precio igual o menor que cero sin enviar solicitud | `rechazaPrecioNoPositivo` |
| PE-HU11-04 | Guardar con el coleccionista activo y mostrar el álbum en su colección (HU06) | `agregaYApareceEnLaColeccion` |
| PE-HU11-05 | Informar si el álbum ya está en la colección sin volver a agregarlo | `informaSiYaEstaEnLaColeccion` |
| PE-HU11-06 | Conservar el borrador ante un error HTTP 500 y permitir reintentar | `conservaElBorradorAnteErrorYPermiteReintentar` |
| PE-HU11-07 | Cancelar cierra el formulario sin enviar solicitud | `cancelarNoAgrega` |
| PE-HU11-08 | Conservar el precio y el estado seleccionados al recrear la actividad | `recrearLaActividadConservaElBorrador` |

Los criterios de aceptación del backlog se cubren con PE-HU11-01 (solo en modo coleccionista), PE-HU11-02 y PE-HU11-03 (precio y estado obligatorios, precio mayor que cero), PE-HU11-04 (el álbum aparece en la colección del coleccionista en HU06) y PE-HU11-05 (si ya está en la colección, se informa y no se vuelve a agregar).

## Pruebas unitarias

- `AddCollectorAlbumViewModelTest` contiene ocho casos: campos vacíos sin envío, precios inválidos (`0`, negativos, no numéricos), envío exitoso con enteros o decimales y estados `Active`/`Inactive`, bloqueo sin perfil de coleccionista válido, aviso `AlreadyInCollection` sin `POST`, prevención de envíos duplicados, error de red con conservación del borrador y reintento, y restauración desde `SavedStateHandle`.
- `CollectorRepositoryTest` verifica que `addAlbum` anexe el álbum al detalle en caché sin otra consulta de red, detecte duplicados en caché y en el servidor, y no altere la caché si el `POST` falla.
- `CollectorViewModelsTest` comprueba que `CollectorDetailViewModel.refreshFromCache()` actualice la colección en memoria sin nuevas llamadas de red.
- `NetworkServiceAdapterTest` y `MappersTest` verifican `isAlbumInCollection`, `addAlbumToCollector` y la conversión de `NewCollectorAlbum` a `AddCollectorAlbumRequestDto`.

## Ejecución

```powershell
.\gradlew.bat assembleDebug testDebugUnitTest lintDebug assembleDebugAndroidTest
.\gradlew.bat connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.class=co.edu.uniandes.vinilos.HU11AddCollectorAlbumTest"
```
