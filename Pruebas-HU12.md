# Pruebas de HU12 — Agregar músicos a una banda

## Alcance

Se verifica la hoja **P12 Agregar músico**, que se abre desde la sección de integrantes del detalle de una banda en modo coleccionista:
- que la opción solo exista para el perfil coleccionista;
- que la lista excluya a los integrantes actuales de la banda;
- la búsqueda sin distinguir tildes ni mayúsculas;
- la selección de uno o varios músicos;
- el registro contra `POST /bands/{bandId}/musicians/{musicianId}`;
- que los músicos aparezcan entre los integrantes de la banda (HU04);
- los estados vacío, sin resultados y de error con reintento;
- la cancelación sin escritura.

`ArtistRepositoryImpl.getAvailableMusicians` combina el detalle de la banda y el listado de artistas, ambos desde la caché cuando ya se consultaron, y excluye a los integrantes. `addMusiciansToBand` envía un `POST` por músico en paralelo y luego trae la banda actualizada. Como en BackVynils un músico pertenece a una sola banda, también descarta las bandas en caché.

Las pruebas de interfaz usan `MockWebServer` dentro del emulador para controlar las respuestas HTTP sin alterar el backend compartido.

## Inventario Espresso

Archivo: [`app/src/androidTest/java/co/edu/uniandes/vinilos/HU12AddBandMemberTest.kt`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/blob/develop/app/src/androidTest/java/co/edu/uniandes/vinilos/HU12AddBandMemberTest.kt).

| ID | Escenario | Tipo | Método |
| --- | --- | :---: | --- |
| PE-HU12-01 | La opción «Agregar músico» no se muestra en modo visitante | P | `opcionAgregarMusicoSoloEstaDisponibleEnModoColeccionista` |
| PE-HU12-02 | La lista muestra el nombre de la banda y excluye a sus integrantes actuales; «Agregar a la banda» empieza deshabilitado | P | `laListaExcluyeALosIntegrantesActualesDeLaBanda` |
| PE-HU12-03 | La búsqueda no distingue tildes ni mayúsculas, y avisa cuando ningún músico coincide | M | `buscaSinTildesYAvisaCuandoNingunMusicoCoincide` |
| PE-HU12-04 | Agregar un músico envía el `POST`, confirma y el músico aparece entre los integrantes | P | `agregaUnMusicoYApareceEntreLosIntegrantes` |
| PE-HU12-05 | Agregar varios músicos a la vez envía un `POST` por músico y todos aparecen | P | `agregaVariosMusicosALaVez` |
| PE-HU12-06 | Un error HTTP 500 se muestra en la hoja y permite reintentar | M | `muestraErrorDelServidorYPermiteReintentar` |
| PE-HU12-07 | Cancelar cierra la hoja sin enviar solicitudes | P | `cancelarRegresaAlDetalleSinAgregarMusicos` |
| PE-HU12-08 | Si todos los músicos ya pertenecen a la banda, se informa y no se puede agregar | N | `avisaCuandoTodosLosMusicosYaPertenecenALaBanda` |

Tipo: **P** positivo, **N** negativo, **M** mixto (falla y luego se recupera).

### Trazabilidad con los criterios de aceptación

| Criterio de aceptación | Escenarios |
| --- | --- |
| Desde el detalle de una banda se abre la lista de músicos para escoger uno. | PE-HU12-02, PE-HU12-04, PE-HU12-05 |
| La lista no incluye a los músicos que ya pertenecen a la banda. | PE-HU12-02, PE-HU12-08 |
| Al agregarlo con éxito, el músico aparece entre los integrantes de la banda (HU04). | PE-HU12-04, PE-HU12-05 |
| La opción solo está disponible en modo coleccionista. | PE-HU12-01 |

## Pruebas unitarias

- `AddBandMemberViewModelTest` contiene nueve casos:
  - exclusión de los integrantes actuales;
  - estado vacío cuando todos ya son integrantes;
  - búsqueda sin tildes que conserva la selección;
  - selección y deselección;
  - sin envío cuando no hay selección;
  - envío de los músicos seleccionados con la banda actualizada;
  - error al guardar y reintento;
  - un segundo envío y los cambios de selección se ignoran mientras se guarda;
  - error de conexión al cargar y reintento.
- `ArtistRepositoryTest` verifica tres cosas: que `getAvailableMusicians` excluya a los integrantes; que `addMusiciansToBand` envíe una petición por músico y deje la banda actualizada en caché; y que, ante una falla, descarte la banda en caché y propague el error.
- `NetworkServiceAdapterTest` verifica `addMusicianToBand` y la traducción de errores 404 y sin conexión a `AppError`.

## Ejecución

```powershell
.\gradlew.bat assembleDebug testDebugUnitTest lintDebug assembleDebugAndroidTest
.\gradlew.bat connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.class=co.edu.uniandes.vinilos.HU12AddBandMemberTest"
```

Se considera satisfactoria cuando todos los casos pasan. `NetworkIdlingResource` sincroniza las peticiones y `awaitView` espera las actualizaciones asíncronas de las listas.

## Resultados

| Ejecución | Dispositivo | Resultado |
| --- | --- | --- |
| `HU12AddBandMemberTest` | Nexus 5, Android 5.0.2 (API 21), 1080 × 1920 | 8 de 8 |
| `HU12AddBandMemberTest` | Medium Phone, API 37, 1080 × 2400 | 8 de 8 |
| Pruebas unitarias del proyecto | JVM | 169 de 169 |
| Android Lint | Reglas por defecto | 0 avisos |

**Defecto encontrado y corregido durante la ejecución:** en Android 5, la búsqueda tomaba el foco al abrir la hoja, el teclado se abría solo y la lista quedaba aplastada. Ahora el teclado solo se abre cuando el usuario toca la búsqueda, y los botones pueden ocupar dos líneas en lugar de cortar el texto.

Volver a [artefactos del Sprint 3](Sprint-3#artefactos-de-prueba).
