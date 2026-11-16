# 📈 Perfilamiento — Sprint 2

Este es el reporte de desempeño de las historias **HU01 a HU08** del release [v2.0.0](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/releases/tag/v2.0.0). Sigue la [sección 7 de la estrategia de pruebas](Estrategia-de-Pruebas-Sprint-2#7-análisis-de-desempeño) y forma parte del [desempeño del Sprint 2](Sprint-2#desempeno).

Las prácticas que se miden aquí están documentadas en estas páginas:
- [Concurrencia y microoptimizaciones](Concurrencia-y-Microoptimizaciones): corrutinas para evitar ANR y Android Lint.
- [Buenas prácticas de memoria](Buenas-Practicas-de-Memoria): `LruCache`, Glide y ciclo de vida de las vistas.

---

## 1. Dispositivos

| Dispositivo | Tipo | Android | RAM | Pantalla | Límite de *heap* por app | Medido por |
| :--- | :--- | :--- | :---: | :--- | :---: | :--- |
| **Huawei Y9 2019** (`JKM-LX3`), gama media-baja de 2019 | Físico | 9 (API 28), EMUI 9.1 | 3 GB | 1080 × 2340, letra del sistema al 130 % | 384 MB | Juan Diego Bolaños |
| **Honor X5d** (`NAA-LX3`), gama de entrada de 2024 | Físico | 15 (API 35), MagicOS 9 | 4 GB | 720 × 1600, letra del sistema al 130 % | 384 MB | Juan Diego Bolaños |
| **Moto g41** (`moto g41`), gama media de 2022 | Físico | 12 (API 31) | 4 GB | 1080 × 2400, letra del sistema al 85 % en la sesión medida | 192 MB | Juan Diego Bolaños |
| **Medium Phone API 37**, emulador de Android Studio en un Mac con Apple Silicon | Emulador | 17 (API 37) | 4 GB | 1080 × 2400, letra al 100 % | 192 MB | Juan Diego Bolaños |

Los dispositivos difieren en fabricante, versión de Android (9, 12, 15 y 17), procesador, RAM y resolución de pantalla.

Se perfiló en **tres teléfonos físicos** de fabricantes y versiones de Android distintos (Android 9, 12 y 15), y en un emulador con la versión más reciente de Android como punto de comparación.

## 2. Procedimiento

1. En cada dispositivo se instaló el **mismo APK**: `vinilos-debug.apk` del release v2.0.0. Se comprobó que su huella SHA-256 coincide con la publicada en el release.
2. Se recorrió el mismo guion de HU01 a HU08 contra el backend compartido mientras se grababa la pantalla:
   - **HU01:** catálogo, desplazamiento y filtro por género.
   - **HU02:** detalle de dos álbumes.
   - **HU03:** listado de artistas.
   - **HU04:** detalle de un músico y de una banda.
   - **HU05:** listado de coleccionistas y búsqueda.
   - **HU06:** detalle de dos coleccionistas, con salto a un artista favorito y a un álbum de la colección.
   - **HU07:** crear un álbum de prueba.
   - **HU08:** agregarle un track.
3. Durante la sesión se muestreó cada ~1,2 s, desde `/proc` del proceso, la **memoria residente (RSS)** y el **% de CPU** de la app.
4. Al final de cada historia se guardaron dos reportes de Android:
   - `adb shell dumpsys meminfo co.edu.uniandes.vinilos`: memoria total (PSS), *heap* Java, nativo y gráficos.
   - `adb shell dumpsys gfxinfo co.edu.uniandes.vinilos`: cuadros totales y cuadros lentos.
5. El **arranque en frío** se midió con `adb shell am start -W` tres veces, forzando el cierre de la app antes de cada medición.
6. Las **peticiones HTTP** se contaron en el registro de OkHttp del APK de depuración, para verificar la caché.

**Sesión del Android Studio Profiler en el Huawei:** [huawei-y9-2019-profiler-live-view.asdb](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/wiki/evidencias/perfilamiento/huawei-y9-2019-profiler-live-view.asdb). Es la exportación de *View Live Telemetry* del mismo recorrido del video, con CPU, memoria, recolección de basura, hilos y red. Se abre en Android Studio desde Profiler → *Past Recordings* → importar.

**Videos de las sesiones:**
- [Huawei Y9 2019](https://youtu.be/OUs7CQbDo-w)
- [Honor X5d](https://youtube.com/shorts/pBzmK_bjrtw)
- [Moto g41](https://youtube.com/shorts/LwVvJTCn2AE)
- [Emulador API 37](https://youtube.com/shorts/uL6xzqBjqj0)

## 3. Resultados por dispositivo

### 3.1 Huawei Y9 2019 (físico)

![CPU y memoria por historia en el Huawei Y9 2019](images/perfilamiento/huawei-y9-2019-cpu-memoria.svg)

**Android Studio Profiler (*View Live Telemetry*) de la misma sesión.** El Profiler empezó unos 15 s antes que el video, así que sus tiempos van 15 s por delante de los de la tabla.

![Línea de tiempo del Android Studio Profiler en el Huawei Y9 2019](images/perfilamiento/huawei-y9-2019-profiler-timeline.png)

Cómo leer la captura:
- **Arriba:** `MainActivity` activa durante toda la sesión, y cada círculo es un toque del usuario.
- **LIVE_CPU:** la línea punteada es el número de hilos de la app. Se estabiliza tras la primera carga y no crece con la navegación: no se quedan hilos abiertos.
- **MEMORY:** la memoria apilada por tipo (Java, nativa, gráficos, código y otros) se mantiene por debajo de 256 MB toda la sesión.
- **Papeleras:** cada ícono es una recolección de basura, seguida de una caída de la memoria. Coinciden con la salida de los detalles en HU06 y HU07, alrededor de 1:50 y 2:35 en el Profiler, y con el cierre de la sesión. La memoria se libera al salir de las pantallas y no crece de forma sostenida.

| Historia | Tramo del video | CPU promedio | CPU máxima | Memoria al entrar | Memoria al salir | Memoria máxima |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| HU01 | 0:05–0:25 | 40 % | 83 % | 133 MB | 176 MB | 177 MB |
| HU02 | 0:25–0:45 | 31 % | 61 % | 192 MB | 206 MB | 209 MB |
| HU03 | 0:45–0:55 | 41 % | 106 % | 217 MB | 216 MB | 234 MB |
| HU04 | 0:55–1:05 | 42 % | 61 % | 211 MB | 222 MB | 224 MB |
| HU05 | 1:05–1:15 | 13 % | 53 % | 222 MB | 228 MB | 228 MB |
| HU06 | 1:15–1:50 | 24 % | 65 % | 228 MB | 210 MB | 244 MB |
| HU07 | 1:50–2:55 | 23 % | 136 % | 209 MB | 174 MB | 230 MB |
| HU08 | 2:55–3:35 | 27 % | 82 % | 174 MB | 194 MB | 215 MB |

La memoria de la tabla es la RSS del proceso. El % de CPU es sobre un núcleo, así que puede pasar de 100 % cuando la app usa varios.

| Medida de la sesión completa | Valor |
| :--- | :--- |
| Arranque en frío (3 mediciones) | 1,90 s · 1,86 s · 1,86 s, promedio **1,87 s** |
| Memoria total (PSS) al inicio y al final | 126 MB → 211 MB |
| *Heap* Java máximo | 19 MB, de 384 MB permitidos |
| Vistas en memoria al final | 600, que bajan a **92** pocos segundos después, tras la recolección de basura |
| Cuadros | 3307 cuadros: mediana de 13 ms, percentil 90 de 26 ms, **41 % lentos** |
| Cierres inesperados y ANR | Ninguno |

**Análisis**
- **Picos de CPU:** coinciden con la carga de portadas al desplazar las listas (HU01 y HU03) y con guardar el álbum (HU07). En el resto de la sesión la CPU vuelve a valores bajos: la interfaz no queda ocupada mientras la red responde.
- **Memoria:** sube al abrir pantallas con imágenes y **baja al salir de los detalles**: de 244 a 185 MB en HU06 y de 225 a 165 MB en HU07. Cuando la recolección de basura libera lo que ya no se usa, no queda un crecimiento sostenido.
- **Swap:** este teléfono manda a *swap* buena parte de la memoria (hasta 91 MB). Por eso el *heap* Java residente es bajo.
- **Fluidez:** el 41 % de cuadros lentos está por debajo del umbral de 50 % de Android vitals. Se midió con el grabador de pantalla del sistema y el Profiler conectados, que también consumen GPU, y con la letra al 130 %.

### 3.2 Honor X5d (físico)

![CPU y memoria por historia en el Honor X5d](images/perfilamiento/honor-x5d-cpu-memoria.svg)

| Historia | Tramo del video | CPU promedio | CPU máxima | Memoria al entrar | Memoria al salir | Memoria máxima |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| HU01 | 0:00–0:20 | 54 % | 139 % | 153 MB | 207 MB | 207 MB |
| HU02 | 0:20–0:34 | 40 % | 54 % | 211 MB | 227 MB | 227 MB |
| HU03 y HU04 | 0:34–0:46 | 39 % | 72 % | 221 MB | 232 MB | 246 MB |
| HU05 y HU06 | 0:46–1:04 | 26 % | 60 % | 224 MB | 237 MB | 250 MB |
| HU07 | 1:04–2:05 | 20 % | 120 % | 236 MB | 230 MB | 255 MB |
| HU08 | 2:05–2:22 | 26 % | 69 % | 232 MB | 239 MB | 254 MB |

En el Honor no se usó el Android Studio Profiler. La evidencia es el muestreo de CPU y memoria de la gráfica, los reportes de `meminfo` y `gfxinfo` y el video de la sesión.

En este recorrido, HU03 y HU04, y HU05 y HU06, se hicieron seguidas y en pocos segundos, así que se agrupan. En HU08 se abrió el álbum creado y el formulario del track, pero el track no se guardó.

| Medida de la sesión completa | Valor |
| :--- | :--- |
| Arranque en frío (3 mediciones) | 1,58 s · 1,43 s · 1,42 s, promedio **1,48 s** |
| Memoria total (PSS) al inicio y al final | 78 MB → 158 MB |
| *Heap* Java al final | 23 MB, de 384 MB permitidos |
| Vistas en memoria al final | 98 |
| Cuadros | 1149 cuadros, **26 % lentos** |
| Cierres inesperados y ANR | Ninguno |

**Análisis**
- **Primera apertura:** en esta sesión fue la primera vez que la app cargaba datos en el teléfono, sin nada en caché. Por eso el catálogo mostró "Sincronizando biblioteca…" unos 15 segundos al inicio de HU01, mientras descargaba la lista y las portadas. En las pantallas siguientes la carga fue inmediata, porque los datos ya estaban en la caché.
- **CPU:** los picos más altos (139 % y 120 %) son esa primera carga del catálogo en HU01 y guardar el álbum en HU07. Fuera de esos momentos la CPU baja a menos de 50 %.
- **Memoria:** sube mientras se abren pantallas con imágenes y se estabiliza alrededor de 225–240 MB desde HU05, sin crecer al seguir navegando. Al final hay 98 vistas, casi las mismas que al empezar.
- **Fluidez:** es mejor que en el Huawei (26 % de cuadros lentos frente a 41 %), con pantalla de menor resolución y Android 15.

### 3.3 Moto g41 (físico)

El primer intento, con la letra del sistema al 130 %, no se pudo completar: el encabezado del catálogo ocupaba toda la pantalla y tapaba los álbumes ([#123](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/123)). La sesión medida se hizo con la letra al 85 % y con el Android Studio Profiler conectado.

![CPU y memoria por historia en el Moto g41](images/perfilamiento/moto-g41-cpu-memoria.svg)

| Historia | Tramo del video | CPU promedio | CPU máxima | Memoria al entrar | Memoria al salir | Memoria máxima |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| HU01 y HU02 | 0:00–0:32 | 37 % | 99 % | 171 MB | 253 MB | 253 MB |
| HU03 y HU04 | 0:32–0:44 | 40 % | 76 % | 243 MB | 222 MB | 243 MB |
| HU05 y HU06 | 0:44–1:04 | 36 % | 65 % | 229 MB | 253 MB | 253 MB |
| HU07 | 1:04–1:46 | 31 % | 111 % | 257 MB | 257 MB | 280 MB |
| HU08 | 1:46–1:53 | 19 % | 120 % | 272 MB | 262 MB | 272 MB |

La tabla y la gráfica son de una segunda sesión con la letra al 85 %, sin cambiar el tamaño de letra durante el recorrido. Al pasar de HU02 a HU04 la memoria baja de 253 a 222 MB, y los picos de CPU coinciden con la carga de portadas y con guardar el álbum.

**Android Studio Profiler (*View Live Telemetry*)** en el Moto g41, entre 1:43 y 2:12 de la sesión. Exportaciones completas: [primera sesión](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/wiki/evidencias/perfilamiento/moto-g41-profiler-live-view.asdb) y [segunda sesión](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/wiki/evidencias/perfilamiento/moto-g41-profiler-live-view-sesion-2.asdb), la de la gráfica.

![Línea de tiempo del Android Studio Profiler en el Moto g41](images/perfilamiento/moto-g41-profiler-timeline.png)

En este tramo la memoria apilada se mantiene plana, por debajo de 160 MB, y el número de hilos (la línea punteada) no cambia: navegar entre pantallas no acumula memoria ni hilos.

| Medida | Valor |
| :--- | :--- |
| Arranque en frío (3 mediciones) | 1,29 s · 1,09 s · 1,08 s, promedio **1,15 s** |
| Memoria total (PSS) al inicio y al final | 71 MB → 120 MB |
| *Heap* Java al final | 20 MB, de 192 MB permitidos |
| *Heap* nativo al final | 39 MB |
| Cuadros | 1448 cuadros: mediana de 29 ms, percentil 90 de 61 ms, **66 % lentos** |
| HU07 y HU08 | Álbum "Prueba Moto" creado y "Track Moto" agregado |
| Cierres inesperados y ANR | Ninguno |

**Análisis**
- **Arranque:** es el más rápido de los tres teléfonos.
- **Memoria:** termina la sesión con la memoria total más baja de los tres (120 MB).
- **Fluidez:** el 66 % de cuadros lentos supera el umbral de 50 %. La medición se hizo con el Profiler y el grabador de pantalla corriendo a la vez, que consumen GPU y CPU en un procesador de gama media (Helio G85) con pantalla 1080 × 2400. Se debe repetir sin las dos herramientas para confirmar si la app cumple el umbral en este teléfono.
- **Muestreo continuo:** en la primera sesión se interrumpió al cambiar el tamaño de letra, porque Android reinicia la app. Por eso se repitió el recorrido sin cambiar la letra; esa segunda sesión es la de la gráfica.

### 3.4 Emulador Medium Phone API 37

![CPU y memoria por historia en el emulador API 37](images/perfilamiento/emulador-api37-cpu-memoria.svg)

| Historia | CPU promedio | CPU máxima | Memoria al entrar | Memoria al salir | Memoria máxima | Memoria total (PSS) al terminar |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| HU01 | 3 % | 12 % | 207 MB | 212 MB | 214 MB | 74 MB |
| HU02 | 5 % | 29 % | 208 MB | 225 MB | 225 MB | 87 MB |
| HU03 | 5 % | 16 % | 210 MB | 214 MB | 214 MB | 76 MB |
| HU04 | 5 % | 28 % | 206 MB | 222 MB | 222 MB | 84 MB |
| HU05 | 2 % | 9 % | 211 MB | 209 MB | 216 MB | 77 MB |
| HU06 | 2 % | 15 % | 209 MB | 212 MB | 228 MB | 74 MB |
| HU07 | 4 % | 25 % | 212 MB | 226 MB | 243 MB | 89 MB |
| HU08 | 2 % | 11 % | 226 MB | 233 MB | 233 MB | 91 MB |

| Medida de la sesión completa | Valor |
| :--- | :--- |
| Arranque en frío | **4,6 a 5,8 s** con la app compilada, y hasta 9,2 s recién instalada |
| *Heap* Java | 11 a 17 MB, de 192 MB permitidos |
| Cierres inesperados y ANR | Ninguno |

**Análisis**
- **CPU:** es mucho menor que en el Huawei, porque el emulador usa los núcleos del Mac.
- **Memoria total (PSS):** se mantiene entre 74 y 91 MB y vuelve a bajar entre historias (87 → 76 MB después de HU02), sin un crecimiento sostenido. La RSS sube unos 25 MB en 7 minutos, lo que corresponde a las cachés acotadas: la `LruCache` de los repositorios y la caché de memoria de Glide.
- **Arranque en frío:** queda cerca del umbral de 5 s por la virtualización y la carga del Mac. En el teléfono físico es de 1,87 s.
- **Fluidez:** en el emulador no es representativa. `gfxinfo` marca casi todos los cuadros como lentos, porque el emulador dibuja con la GPU del Mac traducida y además estaba grabando la pantalla. Por eso la fluidez se evalúa en los teléfonos físicos.

## 4. Red y caché

Peticiones HTTP de la sesión del emulador, tomadas del registro de OkHttp:

| Hora | Petición | Historia |
| :--- | :--- | :--- |
| 22:39:03 | `GET /albums` | HU01 |
| 22:39:33 | `GET /albums/100` | HU02 (*Buscando América*) |
| 22:39:48 | `GET /albums/102` | HU02 (*A Night at the Opera*) |
| 22:40:04.529 · 22:40:04.552 | `GET /bands` · `GET /musicians` | HU03, **en paralelo** |
| 22:40:21 | `GET /musicians/100` | HU04 (*Rubén Blades*) |
| 22:40:31 | `GET /bands/101` | HU04 (*Queen*) |
| 22:40:41 | `GET /collectors` | HU05 |
| 22:41:01.638 · 22:41:01.651 | `GET /collectors/100` · `GET /collectors/100/albums` | HU06 (*Manolo Bellon*), **en paralelo** |
| 22:41:33 | `GET /collectors/101` · `GET /collectors/101/albums` | HU06 (*Jaime Monsalve*) |
| 22:44:35 · 22:44:36 | `POST /albums` · `GET /albums` | HU07: crear invalida el catálogo |
| 22:46:17 | `POST /albums/109/tracks` | HU08 |

**Lo que muestra:**
- **La caché evita peticiones repetidas.**
  - *Rubén Blades* se abrió dos veces (HU04 y desde los favoritos de HU06) y se pidió una sola vez.
  - *Buscando América* se abrió dos veces (HU02 y desde la colección de HU06) y se pidió una sola vez.
  - El listado de coleccionistas se usó en HU05 y en el selector de perfil de HU07, y se pidió una vez.
- **Las consultas independientes van en paralelo.** Músicos y bandas salen con 23 ms de diferencia, y el contacto y los álbumes del coleccionista con 13 ms.
- **Las escrituras actualizan la caché sin consultas extra.** Después de crear el álbum, el catálogo se vuelve a pedir una vez para incluirlo. Después de agregar el track, el detalle se actualiza en memoria, sin otro `GET /albums/109`.

## 5. Criterios de aceptación

Comparación con los [criterios de la estrategia](Estrategia-de-Pruebas-Sprint-2#76-criterios-de-aceptación-del-desempeño):

| Criterio | Umbral | Huawei Y9 2019 | Honor X5d | Moto g41 | Emulador API 37 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ANR y cierres inesperados | Ninguno | ✅ Ninguno | ✅ Ninguno | ✅ Ninguno | ✅ Ninguno |
| Hilo principal | Sin red ni disco | ✅ La interfaz responde mientras carga. Las consultas corren en corrutinas en `Dispatchers.IO` ([detalle](Concurrencia-y-Microoptimizaciones#1-concurrencia-para-evitar-anr)). | ✅ Igual | ✅ Igual | ✅ Igual |
| Memoria | Sin crecimiento sostenido | ✅ Baja al salir de los detalles; las vistas vuelven a 92 | ✅ Se estabiliza desde HU05; 98 vistas al final | ✅ PSS final de 120 MB, la más baja | ✅ La PSS vuelve a bajar entre historias |
| Red | Sin peticiones repetidas con caché vigente | Sin registro (el sistema no conservó el log de OkHttp) | Sin registro (MagicOS filtra el log de OkHttp) | ✅ `POST /albums` → un solo `GET /albums`; tras `POST /albums/111/tracks` no se vuelve a pedir el álbum | ✅ Ver la [sección 4](#4-red-y-caché) |
| Arranque en frío | Menos de 5 s | ✅ 1,87 s | ✅ 1,48 s | ✅ 1,15 s | ⚠️ 4,6 a 5,8 s, por la virtualización |
| Fluidez | Menos del 50 % de cuadros lentos | ✅ 41 % | ✅ 26 % | ⚠️ 66 %, con el Profiler y el grabador activos | No representativa en el emulador |

## 6. Defectos encontrados

La prueba real en el Huawei, con la letra del sistema al 130 %, encontró cuatro defectos de interfaz. Los títulos partidos (#123) también se ven en el Honor X5d y en el Moto g41, que usan el mismo tamaño de letra. En el Moto el encabezado tapa el catálogo, y para seguir hubo que reducir la letra del sistema. Se reportaron como issues con label `bug`:

| Issue | Defecto | Severidad |
| :--- | :--- | :--- |
| [#123](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/123) | Los títulos de las pantallas principales se parten a mitad de palabra. En el Moto g41 tapan el catálogo y bloquean HU01, HU02 y HU07 | Alta |
| [#124](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/124) | Textos recortados: "Nuevo álbum" y la pestaña "Coleccionistas" | Baja |
| [#125](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/125) | Enter en la descripción agrega líneas vacías y no cierra el teclado | Baja |
| [#126](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/126) | El teclado tapa el campo de descripción | Media |

Ninguno es de desempeño: no hubo consumo de recursos fuera de los umbrales en el teléfono físico.

## 7. Datos crudos

Las series de CPU y memoria, los reportes de `meminfo` y `gfxinfo` por historia, los arranques en frío y el registro de peticiones HTTP están guardados con los videos de cada sesión. Las gráficas se generaron a partir de esas series.
