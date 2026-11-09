# Pruebas de HU05 — Listado de coleccionistas

## Alcance

Se verifica el listado de P06 y la selección de un coleccionista: nombres y correos de la API, búsqueda por nombre, estados de carga, vacío y error, reintento y conservación del estado. Se comprueba que el nombre y el correo del destino correspondan al coleccionista seleccionado.

La implementación usa Fragments/XML, RecyclerView, LiveData y los selectores `withId` y `withText` de Espresso. Las pruebas de esta historia consultan un servidor HTTP controlado con MockWebServer dentro del emulador. Los identificadores 7 y 42 permiten comprobar que la selección usa el identificador del coleccionista, incluso después de filtrar.

## Inventario Espresso

Archivo: `app/src/androidTest/java/co/edu/uniandes/vinilos/HU05CollectorListTest.kt`.

| ID | Escenario | Método |
| --- | --- | --- |
| PE-HU05-01 | Mostrar nombres y correos de la respuesta | muestraNombresYCorreosDelListado |
| PE-HU05-02 | Buscar sin distinguir tildes ni mayúsculas y limpiar | buscaSinTildesYRecuperaElListadoAlLimpiar |
| PE-HU05-03 | Mostrar búsqueda sin coincidencias y permitir otra consulta | informaBusquedaSinResultadosYPermiteOtraConsulta |
| PE-HU05-04 | Abrir el coleccionista correcto, recrear su detalle y volver con la búsqueda | abreElColeccionistaSeleccionadoYConservaBusquedaAlVolver |
| PE-HU05-05 | Conservar la búsqueda al recrear la pantalla | conservaLaBusquedaAlRecrearLaPantalla |
| PE-HU05-06 | Mostrar estado vacío ante una respuesta sin coleccionistas | muestraEstadoVacioCuandoNoHayColeccionistas |
| PE-HU05-07 | Recuperarse de un error HTTP 500 mediante reintento | permiteReintentarDespuesDeUnErrorDelServidor |
| PE-HU05-08 | Mostrar carga mientras la respuesta está pendiente | muestraCargaMientrasEsperaLaRespuesta |

Los criterios del backlog se cubren con PE-HU05-01 (nombres en el listado) y PE-HU05-04 (navegación al coleccionista seleccionado). El resto verifica la búsqueda del prototipo y el manejo de estados.

## Pruebas unitarias

`CollectorViewModelsTest` contiene nueve casos: mapeo de nombres y correos, normalización y limpieza de búsqueda sin nuevas consultas, distinción entre listado vacío y filtro sin resultados, restauración de la consulta guardada, error de conexión y recuperación, caché compartida entre listado y detalle, recuperación del detalle sin caché, identificador inexistente y reintento desde el detalle.

## Ejecución

```powershell
.\gradlew.bat testDebugUnitTest lintDebug
.\gradlew.bat connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.class=co.edu.uniandes.vinilos.HU05CollectorListTest"
```

Para comprobar las historias anteriores, ejecutar `connectedDebugAndroidTest` sin el filtro de clase. Estas pruebas requieren los datos semilla del backend compartido. Los casos de HU05 no modifican la base de datos.

Se considera satisfactoria la ejecución cuando todos los casos pasan, sin fallos ni errores. `NetworkIdlingResource` sincroniza las consultas; `awaitView` espera las actualizaciones asíncronas del listado. La prueba de carga controla la respuesta con un latch.

Los [resultados del 8 de noviembre](Resultados-de-Pruebas-2026-11-08) registran la versión evaluada, el dispositivo y las evidencias de ejecución.
