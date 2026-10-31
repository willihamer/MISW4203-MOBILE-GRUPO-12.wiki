# Resultados de pruebas — 31 de octubre de 2026

Fecha: 31 de octubre de 2026. Rama de trabajo: `feature/HU02-detalle-album`, basada en `develop` (`056b206`). Este informe complementa la [estrategia del equipo](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/wiki/Estrategia-de-Pruebas-Sprint-1).

**Estado de la implementación evaluada:** cambios locales del proyecto Android, pendientes de commit, revisión e integración. Estos resultados no corresponden a un release publicado.

## Alcance y entorno

Se conservan las pruebas existentes de HU01, HU03, HU04 y selección de perfil. Se agregan HU02, recorridos entre historias y escenarios HTTP controlados con MockWebServer. La implementación usa Fragments/XML y selectores Espresso `withId`; el paquete real es `co.edu.uniandes.vinilos`. Las referencias a Compose, `testTag` y `com.example.vinilosapp` en la estrategia publicada deben alinearse con esta implementación.

Los escenarios positivos consultan el backend compartido por HTTPS. Los negativos usan MockWebServer dentro del dispositivo: no modifican datos ni provocan errores en el backend compartido. Cada prueba inicia con un contenedor, cachés y perfil independientes. La sincronización usa `NetworkIdlingResource`; la prueba de carga controla la respuesta con un latch. Las aserciones afectadas por `AsyncListDiffer` esperan la condición de UI hasta cinco segundos mediante el bucle principal de Espresso, sin pausas fijas.

## Trazabilidad de los 15 escenarios de la estrategia

| ID | Implementación Espresso |
| --- | --- |
| PE-TR-01 | ProfileSelectionTest.elVisitanteEntraAlCatalogo |
| PE-HU01-01 | HU01AlbumCatalogTest.recorreLosCuatroAlbumesDelCatalogo |
| PE-HU01-02 | HU01AlbumCatalogTest.muestraElCatalogoConNombreArtistaAnioYGenero |
| PE-HU01-03 | AlbumErrorFlowTest.muestraCargaMientrasEsperaLaRespuesta |
| PE-HU01-04 | AlbumErrorFlowTest.catalogoError500PermiteReintentar |
| PE-HU01-05 | AlbumErrorFlowTest.catalogoError500PermiteReintentar |
| PE-HU01-06 | AlbumErrorFlowTest.catalogoVacioMuestraEstadoVacio |
| PE-HU01-07 | HU02AlbumDetailTest.muestraInformacionCompletaYTracks |
| PE-HU02-01 | HU02AlbumDetailTest.muestraInformacionCompletaYTracks |
| PE-HU02-02 | HU02AlbumDetailTest.muestraInformacionCompletaYTracks |
| PE-HU02-03 | HU02AlbumDetailTest.muestraInformacionCompletaYTracks |
| PE-HU02-04 | HU02AlbumDetailTest.albumSinTracksMuestraMensaje |
| PE-HU02-05 | HU02AlbumDetailTest.cerrarRegresaAlCatalogo y recrearActivityConservaElDetalle |
| PE-HU02-06 | AlbumErrorFlowTest.detalleErrorPermiteReintentar |
| PE-HU02-07 | AlbumErrorFlowTest.detalle404MuestraMensajeSinCerrarLaApp |

Una prueba puede verificar varios escenarios; el número de métodos no equivale al número de criterios cubiertos. Además se verifican búsqueda y filtros, selección de coleccionista, cambio de perfil, detalle de músico/banda, navegación a álbum desde artista y regreso, y restauración del detalle tras recrear la Activity.

## Inventario automatizado

| Clase | Casos | Propósito |
| --- | ---: | --- |
| HU01AlbumCatalogTest | 6 | Catálogo, campos, búsqueda, filtros, vacío por búsqueda y pestañas |
| HU02AlbumDetailTest | 6 | Datos, tracks, ausencia de tracks, cierre, recreación y navegación cruzada |
| HU03ArtistListTest | 5 | Músicos/bandas, búsqueda, filtros y navegación |
| HU04ArtistDetailTest | 4 | Detalle de músico/banda, álbumes y regreso |
| ProfileSelectionTest | 3 | Visitante, coleccionista y cambio de perfil |
| AlbumErrorFlowTest | 5 | Carga controlada, 500/reintento, catálogo vacío y 404 |
| **Total Espresso** | **29** | API real y servidor HTTP controlado |

Las pruebas unitarias cubren mappers, Service Adapter, repositorios, ViewModels y utilidades. HU02 incorpora casos de detalle con tracks, sin tracks, 404, recuperación tras falta de conexión, caché por id, actualización forzada y separación de caché de catálogo/detalle.

## Resultados

| Comprobación | Resultado | Evidencia |
| --- | --- | --- |
| Compilación APK debug | Correcta | [SHA-256 del APK](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/pruebas/2026-10-31/apk-sha256.txt) |
| Unitarias | 62 casos, 0 fallos, 0 errores | [Casos por clase](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/pruebas/2026-10-31/unitarias.json) |
| Espresso API 37 | 29 casos, 0 fallos, 0 errores | [Salida original](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/pruebas/2026-10-31/espresso-api37.txt) |
| Espresso API 27 | 29 casos, 0 fallos | [Salida original](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/pruebas/2026-10-31/espresso-api27.txt) |
| Espresso API 24 | 29 casos, 0 fallos | [Salida original](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/pruebas/2026-10-31/espresso-api24.txt) |
| Lint debug | 0 errores, 37 advertencias | [Diagnósticos](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/pruebas/2026-10-31/lint.json) |

Matriz ejecutada: API 24 y API 27 en emuladores de 720 × 1600 px; API 37 en el emulador Medium Phone de 1080 × 2400 px. **87 ejecuciones Espresso satisfactorias (29 casos en cada API)**. [Resumen y huellas de ambos APK](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/pruebas/2026-10-31/resumen.json).

Las advertencias incluyen actualizaciones disponibles de dependencias, atributos de accesibilidad usados solo en versiones superiores, recursos sin uso y mejoras de presentación/localización. No se actualizaron bibliotecas de producción durante este cierre. MockWebServer usa la misma versión de OkHttp del proyecto.

Revisión visual en API 27: [datos del álbum](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/images/pruebas/2026-10-31/hu02-api27.png) y [descripción y tracks](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/images/pruebas/2026-10-31/hu02-tracks-api27.png). Se comprobó el recorrido de visitante a catálogo y detalle contra el backend compartido. No equivale a completar los seis casos manuales de la estrategia.

## Defectos corregidos durante la integración

| Defecto | Corrección | Verificación |
| --- | --- | --- |
| Álbumes sin destino desde catálogo y detalle de artista | Pantalla HU02 y navegación por id | HU02AlbumDetailTest |
| Recurso de estilo exige API 28 dentro de valores generales | Estilo base y variante `values-v28` | Lint y matriz de ejecución |
| Selector de texto ambiguo en la prueba de pestañas HU01 | Usar ids de las pestañas | HU01AlbumCatalogTest |
| Texto de pestaña sin área visible durante navegación HU03 | Pulsar contenedor por id; mismo criterio para HU04 | Suite integrada |
| Aserciones de listas antes de completar el diff asíncrono en API 27 | Espera acotada por condición de UI en el APK de pruebas | Suite integrada en las tres APIs |
| Cachés podían compartirse entre pruebas | Contenedor independiente por prueba, solo en el APK de tests | Suite real y MockWebServer combinadas |

## Reproducción

```powershell
.\gradlew.bat assembleDebug testDebugUnitTest lintDebug --max-workers=2
$env:ANDROID_SERIAL="emulator-5554"
.\gradlew.bat connectedDebugAndroidTest --max-workers=2
```

Seleccionar el serial real que muestra `adb devices`. También se ejecutó directamente el APK de pruebas ya compilado en cada emulador:

```powershell
.\gradlew.bat assembleDebugAndroidTest
adb -s SERIAL install -r app/build/outputs/apk/debug/app-debug.apk
adb -s SERIAL install -r app/build/outputs/apk/androidTest/debug/app-debug-androidTest.apk
adb -s SERIAL shell settings put global window_animation_scale 0
adb -s SERIAL shell settings put global transition_animation_scale 0
adb -s SERIAL shell settings put global animator_duration_scale 0
adb -s SERIAL shell am instrument -w -r co.edu.uniandes.vinilos.test/co.edu.uniandes.vinilos.testutil.VinilosTestRunner
```

Sustituir `SERIAL` por el dispositivo. La confirmación es `OK (29 tests)`, no solo el código de salida de ADB. El servidor compartido debe conservar los datos semilla. Los reportes originales quedan en `app/build/test-results/testDebugUnitTest/`, `app/build/outputs/androidTest-results/connected/debug/` y `app/build/reports/`. Las evidencias conservadas se enlazan en la sección de resultados.

## Cierre de entrega

Este informe no sustituye la revisión por pares ni acredita pruebas manuales de accesibilidad con TalkBack, dispositivos físicos o una revisión exhaustiva del prototipo. Las actas y retrospectivas se mantienen como tareas documentales del equipo. La integración, publicación en la wiki y release deben corresponder al commit aprobado; si cambia el código, se evalúa qué pruebas repetir.

Volver a [artefactos de prueba del Sprint 1](Sprint-1#artefactos-de-prueba) · [artefactos de prueba del Sprint 2](Sprint-2#artefactos-de-prueba).
