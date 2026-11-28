# 🧪 Resultados de pruebas — Sprint 3

Evidencia de la ejecución de las pruebas de la entrega final sobre la versión con las **doce historias** integradas en `develop` ([`d897807`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/commit/d8978079389c5e2b3d0467acc8f184ecea42e733)). Reúne en una sola página las herramientas de la [estrategia de pruebas](Estrategia-de-Pruebas-Sprint-3#3-tnt-técnicas-niveles-y-tipos-de-pruebas):

| Herramienta | Tipo de prueba | Sección |
| :--- | :--- | :---: |
| **Espresso** | E2E automatizada con guion | [Espresso](#espresso) |
| **Robo test de Firebase Test Lab** | Reconocimiento con exploración sistemática | [Robo test](#robo) |
| **Android Monkey** | Reconocimiento aleatorio | [Monkey](#monkey) |

## Resumen

| Comprobación | Resultado | Evidencia |
| :--- | :--- | :--- |
| Espresso, Nexus 5 con Android 5.0 (API 21) | 86 de 86 escenarios | [Salida de la ejecución](evidencias/pruebas/2026-11-25/espresso-api21.txt) |
| Espresso, Medium Phone (API 37) | 86 de 86 escenarios | [Salida de la ejecución](evidencias/pruebas/2026-11-25/espresso-api37.txt) |
| Pruebas unitarias | 169 casos, 0 fallos | `testDebugUnitTest` |
| Android Lint, reglas por defecto | 0 avisos | `lintDebug` |
| **Regresión del release v3.0.0:** Espresso, Medium Phone (API 37) | **90 de 90** escenarios: los 86 anteriores y 4 nuevos de las correcciones | [Resultado JUnit](evidencias/pruebas/2026-11-27/espresso-api37-release.xml) |
| **Regresión del release v3.0.0:** pruebas unitarias y Lint | 173 casos, 0 fallos · 0 avisos de Lint | `testDebugUnitTest` · `lintDebug` |
| Robo test, Pixel 3 (API 28) | Passed: 105 acciones, 35 pantallas, sin cierres ni ANR | [Acciones](evidencias/pruebas/2026-11-25/robo-pixel3-api28-acciones.json) · [Accesibilidad](evidencias/pruebas/2026-11-25/robo-pixel3-api28-accesibilidad.json) |
| Robo test, Medium Phone (API 36) | Passed: 110 acciones, 29 pantallas, sin cierres ni ANR | [Acciones](evidencias/pruebas/2026-11-25/robo-mediumphone-api36-acciones.json) · [Accesibilidad](evidencias/pruebas/2026-11-25/robo-mediumphone-api36-accesibilidad.json) |
| Monkey, Medium Phone (API 37), semillas 12, 34 y 56 | 15.000 eventos, sin cierres ni ANR después de corregir [#136](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/136) | [Salidas de Monkey](#m2-resultados) |
| Monkey, Huawei Y9 2019 físico (Android 9), semillas 78, 90 y 21 | 15.000 eventos, sin cierres ni ANR después de corregir [#136](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/136) | [Salidas de Monkey](#m2-resultados) |
| Defectos encontrados | 2 de la app con Espresso y 1 con Monkey ([#136](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/136)), corregidos | [Reportes de defectos del Sprint 3](Reportes-de-Defectos-Sprint-3) · [Monkey](#monkey) |

APK evaluado el 25 de noviembre: `app-debug.apk` ([SHA-256](evidencias/pruebas/2026-11-25/apk-sha256.txt)). Monkey y la regresión del release se ejecutaron el 27 de noviembre, sobre el código del [release v3.0.0](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/releases/tag/v3.0.0) ([SHA-256 del APK](evidencias/pruebas/2026-11-27/vinilos-debug-v3.0.0.apk.sha256)).

**Pendiente:** la regresión del release en el Nexus 5 con API 21. Las correcciones de #119, #123 a #126 y [#136](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/136), posteriores a la ejecución en API 21 del 25 de noviembre, solo se verificaron en API 37, porque la imagen de API 21 no arranca en el equipo con Apple Silicon que las ejecutó.

---

<a id="espresso"></a>

## Pruebas E2E con Espresso

Los 86 escenarios de las [14 clases de Espresso](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/tree/develop/app/src/androidTest/java/co/edu/uniandes/vinilos) se ejecutaron completos en los dos emuladores de la [matriz de dispositivos](Estrategia-de-Pruebas-Sprint-3#52-matriz-de-dispositivos). Las lecturas usan el backend desplegado; los errores HTTP y todas las escrituras (HU07 a HU12) usan MockWebServer, para no alterar los datos compartidos.

| Clase | Historia | Escenarios | Nexus 5, API 21 | Medium Phone, API 37 |
| :--- | :--- | :---: | :---: | :---: |
| `AlbumErrorFlowTest` | Errores HTTP y estados de carga del catálogo y el detalle | 5 | 5 de 5 | 5 de 5 |
| `HU01AlbumCatalogTest` | HU01 | 6 | 6 de 6 | 6 de 6 |
| `HU02AlbumDetailTest` | HU02 | 6 | 6 de 6 | 6 de 6 |
| `HU03ArtistListTest` | HU03 | 5 | 5 de 5 | 5 de 5 |
| `HU04ArtistDetailTest` | HU04 | 4 | 4 de 4 | 4 de 4 |
| `HU05CollectorListTest` | HU05 | 8 | 8 de 8 | 8 de 8 |
| `HU06CollectorDetailTest` | HU06 | 7 | 7 de 7 | 7 de 7 |
| `HU07CreateAlbumTest` | HU07 | 6 | 6 de 6 | 6 de 6 |
| `HU08AddTrackTest` | HU08 | 7 | 7 de 7 | 7 de 7 |
| `HU09AddCommentTest` | HU09 | 7 | 7 de 7 | 7 de 7 |
| `HU10AddFavoriteArtistTest` | HU10 | 6 | 6 de 6 | 6 de 6 |
| `HU11AddCollectorAlbumTest` | HU11 | 8 | 8 de 8 | 8 de 8 |
| `HU12AddBandMemberTest` | HU12 | 8 | 8 de 8 | 8 de 8 |
| `ProfileSelectionTest` | Selección de perfil | 3 | 3 de 3 | 3 de 3 |
| **Total** | | **86** | **86 de 86** | **86 de 86** |

Duración de la suite: 9 min 7 s en API 21 y 4 min 37 s en API 37.

**Defectos encontrados:** en la primera regresión fallaban cuatro escenarios. Dos eran defectos de la app ([#132](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/132) y [#133](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/133)) y dos, problemas de las pruebas. Se corrigieron en el [PR #134](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/134) antes de la ejecución que reporta esta página. El análisis está en [Reportes de defectos del Sprint 3](Reportes-de-Defectos-Sprint-3).

**Reproducción**, con un emulador conectado:

```powershell
.\gradlew.bat testDebugUnitTest lintDebug connectedDebugAndroidTest
```

---

<a id="robo"></a>

## Reconocimiento: exploración sistemática con Robo test

Prueba de reconocimiento por exploración sistemática con **Robo test de Firebase Test Lab**, según la [sección 7.2 de la estrategia de pruebas](Estrategia-de-Pruebas-Sprint-3#72-exploración-sistemática-robo-test).

A diferencia de las pruebas con Espresso, Robo test no sigue un guion. Analiza la estructura de cada pantalla, ejecuta las acciones posibles (tocar, escribir, desplazar y volver) y lleva la cuenta de lo que ya visitó para llegar a pantallas nuevas. A diferencia de Monkey, no toca posiciones al azar: recorre los elementos de la interfaz uno por uno. El oráculo es implícito: la app no debe cerrarse, mostrar un ANR ni quedar en una pantalla sin salida.

| Elemento | Valor |
| :--- | :--- |
| Fecha | 25 de noviembre de 2026 |
| Herramienta | Robo test de Firebase Test Lab, proyecto `vinilos-grupo12` (plan Spark, sin costo) |
| APK | `app-debug.apk` de `develop` con las 12 historias (commit `d897807`) |
| Backend | Desplegado en Cloud Run, para que los dispositivos de Test Lab lo alcancen |
| Duración | 5 minutos de exploración por dispositivo |
| Comando | `gcloud firebase test android run --type robo --app app-debug.apk --device model=blueline,version=28,locale=es,orientation=portrait --device model=MediumPhone.arm,version=36,locale=es,orientation=portrait --timeout 300s` |
| Reporte en la consola | [Matriz de Test Lab](https://console.firebase.google.com/project/vinilos-grupo12/testlab/histories/bh.9d88aec500246cb1/matrices/6511039744993254490) |

### R.1 Resultado

| Dispositivo | Tipo | Android | Resultado | Acciones | Pantallas distintas | Cierres | ANR |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Pixel 3 | Físico | 9 (API 28) | ✅ Passed | 105 | 35 | 0 | 0 |
| Medium Phone | Virtual | 16 (API 36) | ✅ Passed | 110 | 29 | 0 | 0 |

Las 215 acciones terminaron con éxito y la pestaña **Problemas de la prueba** no reporta ninguno en los dos dispositivos. En el logcat no hay `FATAL EXCEPTION` ni `ANR in` del paquete de la app.

**Acciones de Robo:**

| Tipo | Pixel 3 | Medium Phone |
| :--- | :---: | :---: |
| Toques | 81 | 80 |
| Texto escrito | 4 | 5 |
| Deslizamientos | 9 | 9 |
| Lanzamientos de la app | 4 | 4 |
| Acciones del sistema (atrás, inicio) | 6 | 11 |


### R.2 Cobertura de las historias

Robo empezó en la bienvenida, entró como **visitante** y como **coleccionista**, y recorrió las tres pestañas en los dos dispositivos.

| Historia | Cobertura del recorrido |
| :--- | :--- |
| HU01 Catálogo de álbumes | Lista, filtros por género y búsqueda, incluido el estado sin resultados. |
| HU02 Detalle de álbum | Detalle con tracks y comentarios, como visitante y como coleccionista. |
| HU03 Listado de artistas | Lista con los filtros Todos, Músicos y Bandas. |
| HU04 Detalle de artista | Detalle de un músico y de una banda con sus álbumes e integrantes. |
| HU05 Listado de coleccionistas | Lista y búsqueda. |
| HU06 Detalle de coleccionista | Datos de contacto, artistas favoritos y colección. |
| HU07 Crear álbum | Abrió el formulario, escribió en los campos y usó el selector de fecha. No completó los obligatorios, así que la validación no dejó enviar. |
| HU08 Asociar track | Mostró la opción "Agregar track" en el detalle del álbum. |
| HU09 Comentar álbum | Abrió la hoja de comentario con la calificación y la reseña. |
| HU10 Artistas favoritos | Mostró el botón de favorito en el detalle del músico. |
| HU11 Agregar álbum a coleccionista | Abrió la hoja y tocó "Agregar" sin precio: la app mostró "Este campo es obligatorio" y no envió nada. |
| HU12 Agregar músicos a una banda | Mostró la opción "Agregar músico" en el detalle de la banda. |

**Escrituras en el backend:** ninguna. Robo hizo 24 peticiones `GET`, todas con respuesta `200`. Los formularios que llenó con texto al azar no pasaron la validación, así que no envió ningún `POST` y los datos compartidos no cambiaron. Las dos peticiones `Canceled` del Medium Phone son cargas canceladas a propósito al cambiar de pantalla (`loadJob?.cancel()`).

| Bienvenida | Perfil de coleccionista | Catálogo como coleccionista | Detalle del músico (HU04, HU10) |
| :---: | :---: | :---: | :---: |
| <img src="images/robo/pixel3-01-bienvenida.jpg" width="180" alt="Bienvenida"> | <img src="images/robo/pixel3-02-perfil-coleccionista.jpg" width="180" alt="Selección del perfil de coleccionista"> | <img src="images/robo/pixel3-03-catalogo-coleccionista.jpg" width="180" alt="Catálogo como coleccionista"> | <img src="images/robo/pixel3-04-detalle-musico.jpg" width="180" alt="Detalle del músico"> |

| Comentar álbum (HU09) | Validación de la colección (HU11) | Detalle de la banda (HU12) | Detalle del coleccionista (HU06) |
| :---: | :---: | :---: | :---: |
| <img src="images/robo/pixel3-05-comentar-album.jpg" width="180" alt="Hoja de comentario"> | <img src="images/robo/pixel3-07-coleccion-validacion.jpg" width="180" alt="Precio obligatorio en la colección"> | <img src="images/robo/pixel3-08-detalle-banda.jpg" width="180" alt="Detalle de la banda con Agregar músico"> | <img src="images/robo/medium-03-detalle-coleccionista.jpg" width="180" alt="Detalle del coleccionista"> |

| Carga de coleccionistas | Filtro sin resultados |
| :---: | :---: |
| <img src="images/robo/medium-01-cargando-coleccionistas.jpg" width="180" alt="Estado de carga"> | <img src="images/robo/medium-02-sin-resultados.jpg" width="180" alt="Filtro sin resultados"> |


### R.3 Hallazgos de accesibilidad

La pestaña **Accesibilidad** revisa cada pantalla visitada con las reglas de Accessibility Scanner. Estos son sus hallazgos y el análisis de cada uno:

| Hallazgo | Dispositivo | Dónde | Análisis |
| :--- | :--- | :--- | :--- |
| **Contraste del texto 2,52:1** en "Cancelar" y "Aceptar" (morado `#7C3AED` sobre `#2B2930`) | Pixel 3 | Selector de fecha del formulario de HU07 | **De la app.** El calendario toma el color primario del tema. El texto normal necesita al menos 4,5:1. |
| **Contraste del texto 4,42:1** en la etiqueta "PRO" | Pixel 3 | Opción "Entrar como coleccionista" de la bienvenida | **De la app.** Queda apenas por debajo de 4,5:1. |
| **Elementos táctiles de 40 × 40 dp** (30 avisos) | Pixel 3 | Días del selector de fecha de HU07 | Del componente de calendario de Material. El selector también permite escribir la fecha. |
| **Ajuste de texto** (9 grupos, prioridad informativa) | Medium Phone | Barra inferior, avatares y tarjetas | Textos que se podrían recortar con letra grande. Es el mismo tema que los defectos de letra grande [#123](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/123) y [#124](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/124). |
| **Contraste de la imagen** (avisos) | Los dos | Ilustraciones de carga, portadas por defecto y fotos por defecto de artistas | Son decorativas y están ocultas para TalkBack. No transmiten información. |
| **Contraste del texto 1,04:1** en un nombre | Pixel 3 | Detalle de artista desplazado | Falso positivo: el texto estaba debajo del encabezado al desplazar, como advierte la misma herramienta. |

Los dos contrastes de texto de la app, el del selector de fecha y el de «PRO», se corrigieron en el [PR #142](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/142): pasaron a 8,40:1 y 8,28:1. El detalle está en [Accesibilidad del Sprint 3](Accesibilidad-Sprint-3#avisos-de-la-exploración-sistemática).

| Selector de fecha de HU07 |
| :---: |
| <img src="images/robo/pixel3-06-selector-fecha.jpg" width="220" alt="Selector de fecha con botones de bajo contraste"> |


### R.4 Rendimiento durante el recorrido

La pestaña **Rendimiento** mide la app mientras Robo la usa. Solo el dispositivo físico entrega métricas:

| Métrica (Pixel 3) | Valor |
| :--- | :--- |
| Tiempo hasta la primera pantalla | 1,12 s |
| CPU de la app | Pico de 21 % |
| Memoria (PSS) | Promedio de 180 MB, pico de 263 MB |
| Red recibida | 4,7 MB en todo el recorrido, sobre todo portadas e imágenes |
| Red enviada | 0,26 MB |

El análisis de CPU y memoria por historia se hace con el perfilamiento en dispositivos físicos.


### R.5 Conclusión

| Criterio de éxito de la estrategia | Resultado |
| :--- | :--- |
| Sin cierres ni ANR | ✅ Ninguno en 215 acciones y dos dispositivos |
| Las historias del visitante y del coleccionista aparecen en el recorrido | ✅ Las doce historias aparecen; Robo abrió los formularios de HU07, HU09 y HU11 |
| Los problemas de la prueba y de accesibilidad se analizan | ✅ Sin problemas de la prueba; los hallazgos de accesibilidad están en [R.3](#r3-hallazgos-de-accesibilidad) |

La exploración sistemática confirma la estabilidad de la app fuera de los escenarios con guion. También confirma que la validación de los formularios protege el backend de datos inválidos.

**Evidencia completa** (video, logcat, capturas de cada pantalla y grafo de rastreo): [reporte de Test Lab](https://console.firebase.google.com/project/vinilos-grupo12/testlab/histories/bh.9d88aec500246cb1/matrices/6511039744993254490). Para abrirlo hace falta acceso al proyecto de Firebase; las cifras y capturas de esta página salen de ese reporte.


---

<a id="monkey"></a>

## Reconocimiento aleatorio con Monkey

Android Monkey, incluido en el SDK, envía a la app una secuencia de eventos al azar: toques, deslizamientos, "atrás" y cambios de app. No conoce la interfaz, a diferencia de Robo test: toca posiciones de la pantalla sin saber qué hay en ellas. Por eso encuentra combinaciones que nadie escribiría en un guion, como dos toques en el mismo botón con 100 ms de diferencia. La semilla fija la secuencia, así que una falla se repite ejecutando de nuevo la misma semilla. El oráculo es implícito: la app no debe cerrarse (`CRASH`) ni dejar de responder (`NOT RESPONDING`).

| Elemento | Valor |
| :--- | :--- |
| Fecha | 27 de noviembre de 2026 |
| APK | `app-debug.apk` de `develop` (`603de45`, las doce historias y las correcciones de #119 y #123 a #126) y, después, el mismo código con la corrección de [#136](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/136) |
| Dispositivos | Emulador Medium Phone (API 37) y Huawei Y9 2019 físico (Android 9, API 28, letra del sistema al 130 %), según la [estrategia § 7.1](Estrategia-de-Pruebas-Sprint-3#71-aleatorias-android-monkey) |
| Semillas | 12, 34 y 56 en el emulador; 78, 90 y 21 en el Huawei. Todas distintas. |
| Eventos | 5.000 por semilla: 60 % toques, 25 % deslizamientos, 10 % "atrás" y 5 % cambio de app |
| Preparación | `adb shell pm clear co.edu.uniandes.vinilos` antes de cada semilla, para empezar en la bienvenida |
| Backend | El compartido en Cloud Run |

```
adb shell monkey -p co.edu.uniandes.vinilos -s <semilla> --throttle 100 --pct-touch 60 --pct-motion 25 --pct-trackball 0 --pct-nav 0 --pct-majornav 10 --pct-appswitch 5 --pct-syskeys 0 --ignore-security-exceptions -v -v 5000
```

### M.1 Primera ejecución: Monkey encontró un cierre

| Dispositivo | Semilla | Resultado | Evidencia |
| :--- | :---: | :--- | :--- |
| Medium Phone, API 37 | 12 | 5.000 eventos sin fallas | [salida](evidencias/pruebas/2026-11-27/monkey/antes-de-la-correccion-136/monkey-api37-seed12.txt) |
| Medium Phone, API 37 | 34 | ❌ Cierre en el evento 27 | [salida](evidencias/pruebas/2026-11-27/monkey/antes-de-la-correccion-136/monkey-api37-seed34.txt) · [traza](evidencias/pruebas/2026-11-27/monkey/antes-de-la-correccion-136/monkey-api37-seed34-crash.txt) |
| Medium Phone, API 37 | 56 | ❌ Cierre en el evento 2.369 | [salida](evidencias/pruebas/2026-11-27/monkey/antes-de-la-correccion-136/monkey-api37-seed56.txt) · [traza](evidencias/pruebas/2026-11-27/monkey/antes-de-la-correccion-136/monkey-api37-seed56-crash.txt) |
| Huawei Y9 2019 | 78 | ❌ Cierre en el evento 3.366 | [salida](evidencias/pruebas/2026-11-27/monkey/antes-de-la-correccion-136/monkey-huawei-y9-seed78.txt) · [traza](evidencias/pruebas/2026-11-27/monkey/antes-de-la-correccion-136/monkey-huawei-y9-seed78-crash.txt) |
| Huawei Y9 2019 | 90 | ❌ Cierre en el evento 2.393 | [salida](evidencias/pruebas/2026-11-27/monkey/antes-de-la-correccion-136/monkey-huawei-y9-seed90.txt) · [traza](evidencias/pruebas/2026-11-27/monkey/antes-de-la-correccion-136/monkey-huawei-y9-seed90-crash.txt) |
| Huawei Y9 2019 | 21 | Interrumpida: el teléfono se desconectó de USB | [salida parcial](evidencias/pruebas/2026-11-27/monkey/antes-de-la-correccion-136/monkey-huawei-y9-seed21.txt) |

Los cuatro cierres tienen la misma causa. En la bienvenida, un doble toque rápido sobre **Entrar como coleccionista** o **Explorar como visitante** pedía dos veces la misma navegación. Para el segundo toque, la pantalla actual ya era el selector de coleccionista, la acción no existía desde ahí y `NavController` lanzaba `IllegalArgumentException`:

```
java.lang.IllegalArgumentException: Navigation action/destination co.edu.uniandes.vinilos:id/action_welcome_to_collectorPicker cannot be found from the current destination Destination(co.edu.uniandes.vinilos:id/collectorPickerDialog)
    at co.edu.uniandes.vinilos.ui.profile.WelcomeFragment.onViewCreated$lambda$2(WelcomeFragment.kt:28)
```

Siguiendo la estrategia, la falla se reprodujo con la misma semilla: la semilla 34 cerró la app 3 de 3 veces, siempre con la misma traza. Se registró como [#136](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/136), con severidad alta. En los listados, el mismo doble toque no cerraba la app pero abría el detalle dos veces.

**Corrección:**
- `Fragment.navigateSafely` solo navega si la acción existe desde la pantalla actual, o si el destino pedido no es el actual. Reemplaza las 18 navegaciones de las 9 pantallas.
- Tres escenarios nuevos en `ProfileSelectionTest` hacen dos toques en el mismo ciclo del hilo principal: en coleccionista, en visitante y en una tarjeta de álbum. Fallaban sin la corrección y pasan con ella.
- Con la corrección, la suite completa de Espresso pasó **90 de 90** en el Medium Phone (API 37); las pruebas unitarias, 173 de 173; Android Lint, 0 avisos.

**Corregido en:** [PR #137](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/137).

<a id="m2-resultados"></a>

### M.2 Resultados después de la corrección

Se repitieron las seis semillas con el APK corregido.

| Dispositivo | Semilla | Eventos | Duración | Cierres | ANR | Evidencia |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| Medium Phone, API 37 | 12 | 5.000 | 185 s | 0 | 0 | [salida](evidencias/pruebas/2026-11-27/monkey/monkey-api37-seed12.txt) |
| Medium Phone, API 37 | 34 | 5.000 | 184 s | 0 | 0 | [salida](evidencias/pruebas/2026-11-27/monkey/monkey-api37-seed34.txt) |
| Medium Phone, API 37 | 56 | 5.000 | 185 s | 0 | 0 | [salida](evidencias/pruebas/2026-11-27/monkey/monkey-api37-seed56.txt) |
| Huawei Y9 2019 | 78 | 5.000 | 193 s | 0 | 0 | [salida](evidencias/pruebas/2026-11-27/monkey/monkey-huawei-y9-seed78.txt) |
| Huawei Y9 2019 | 90 | 5.000 | 197 s | 0 | 0 | [salida](evidencias/pruebas/2026-11-27/monkey/monkey-huawei-y9-seed90.txt) |
| Huawei Y9 2019 | 21 | 5.000 | 197 s | 0 | 0 | [salida](evidencias/pruebas/2026-11-27/monkey/monkey-huawei-y9-seed21.txt) |
| **Total** | | **30.000** | | **0** | **0** | |

El `logcat -b crash` de las seis ejecuciones quedó vacío (archivos `*-crash.txt` de la misma carpeta).

### M.3 Observaciones

- **Pérdida de conexión.** Monkey bajó el panel rápido del sistema y apagó el Wi-Fi: tres veces en el Huawei ([registro](evidencias/pruebas/2026-11-27/monkey/wifi-reactivado-huawei.txt)) y en el emulador, donde además activó el modo avión. La app mostró su estado de error con **Reintentar** ("No pudimos cargar los coleccionistas") y no se cerró. Como el oráculo de Monkey es solo la estabilidad, el Wi-Fi del Huawei se reactivó por adb cada vez, para que el resto de la ejecución recorriera pantallas con datos.
- **Cobertura desigual.** Cada semilla empieza en la bienvenida y la pantalla por defecto es el catálogo de álbumes. Las tarjetas ocupan casi toda la pantalla, así que la mayoría de los toques abren un detalle de álbum y "atrás" regresa al catálogo. El resto de pantallas aparece menos porque exige un toque preciso en una pestaña, el chip de perfil o "Entrar como coleccionista". Monkey no reemplaza la cobertura de las pruebas con guion: la complementan [Espresso](#espresso), que cubre las doce historias escenario por escenario, y [Robo test](#robo), que las recorre de forma sistemática.
- **Grabación de pantalla en el Huawei.** Desde el panel rápido, Monkey también inició el grabador de pantalla del teléfono. No afectó la prueba.

### M.4 Conclusión

| Criterio de éxito de la estrategia | Resultado |
| :--- | :--- |
| Las 6 ejecuciones terminan sin `CRASH` ni `ANR` | ✅ Después de corregir [#136](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/136): 30.000 eventos en dos dispositivos, sin cierres ni ANR |
| Una falla se reproduce con la misma semilla y se registra como issue `bug` | ✅ La semilla 34 reprodujo el cierre 3 de 3 veces; se registró como [#136](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/136) |

Monkey encontró el único cierre de la app del Sprint 3, un defecto que ni los escenarios con guion ni Robo test habían provocado: un usuario real lo dispara con un doble toque rápido al entrar a la app.

---

Volver al [Sprint 3](Sprint-3#artefactos-de-prueba).
