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
| **Medium Phone API 37**, emulador de Android Studio en un Mac con Apple Silicon | Emulador | 17 (API 37) | 4 GB | 1080 × 2400, letra al 100 % | 192 MB | Juan Diego Bolaños |

Los dos dispositivos difieren en versión de Android (9 y 17), en fabricante, en RAM y en tamaño de letra.

> **Pendiente:** el enunciado pide **tres dispositivos físicos**. El emulador sirve de comparación, pero no reemplaza a un teléfono. Los otros dos celulares se miden con el mismo procedimiento y se agregan a este reporte.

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

### 3.2 Emulador Medium Phone API 37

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

| Criterio | Umbral | Huawei Y9 2019 | Emulador API 37 |
| :--- | :--- | :--- | :--- |
| ANR y cierres inesperados | Ninguno | ✅ Ninguno | ✅ Ninguno |
| Hilo principal | Sin red ni disco | ✅ La interfaz responde mientras carga. Las consultas corren en corrutinas en `Dispatchers.IO` ([detalle](Concurrencia-y-Microoptimizaciones#1-concurrencia-para-evitar-anr)). | ✅ Igual |
| Memoria | Sin crecimiento sostenido | ✅ Baja al salir de los detalles; las vistas vuelven a 92 | ✅ La PSS vuelve a bajar entre historias |
| Red | Sin peticiones repetidas con caché vigente | — | ✅ Ver la [sección 4](#4-red-y-caché) |
| Arranque en frío | Menos de 5 s | ✅ 1,87 s | ⚠️ 4,6 a 5,8 s, por la virtualización |
| Fluidez | Menos del 50 % de cuadros lentos | ✅ 41 % | No representativa en el emulador |

## 6. Defectos encontrados

La prueba real en el Huawei, con la letra del sistema al 130 %, encontró cuatro defectos de interfaz. Se reportaron como issues con label `bug`:

| Issue | Defecto | Severidad |
| :--- | :--- | :--- |
| [#123](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/123) | Los títulos de las pantallas principales se parten a mitad de palabra | Baja |
| [#124](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/124) | Textos recortados: "Nuevo álbum" y la pestaña "Coleccionistas" | Baja |
| [#125](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/125) | Enter en la descripción agrega líneas vacías y no cierra el teclado | Baja |
| [#126](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/126) | El teclado tapa el campo de descripción | Media |

Ninguno es de desempeño: no hubo consumo de recursos fuera de los umbrales en el teléfono físico.

## 7. Datos crudos

Las series de CPU y memoria, los reportes de `meminfo` y `gfxinfo` por historia, los arranques en frío y el registro de peticiones HTTP están guardados con los videos de cada sesión. Las gráficas se generaron a partir de esas series.
