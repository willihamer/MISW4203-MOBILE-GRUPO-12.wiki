# 📈 Perfilamiento — Sprint 3

Este es el reporte de desempeño de las **doce historias (HU01 a HU12)** del release [v3.0.0](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/releases/tag/v3.0.0). Sigue la [sección 9 de la estrategia de pruebas](Estrategia-de-Pruebas-Sprint-3#9-análisis-de-desempeño) y repite el procedimiento del [perfilamiento del Sprint 2](Perfilamiento-Sprint-2), ahora con HU09 a HU12.

Las prácticas que se miden aquí están documentadas en [Buenas prácticas del Sprint 3](Buenas-Practicas-Sprint-3) y [Microoptimizaciones del Sprint 3](Microoptimizaciones-Sprint-3).

> Medido el 27 de noviembre de 2026 en los tres teléfonos físicos.

---

## 1. Dispositivos

| Dispositivo | Tipo | Android | RAM | Pantalla | Red en la sesión |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **Huawei Y9 2019** (`JKM-LX3`), gama media-baja de 2019 | Físico | 9 (API 28), EMUI 9.1 | 3 GB | 1080 × 2340, letra del sistema al 130 % | Wi-Fi |
| **Honor X5d** (`NAA-LX3`), gama de entrada de 2024 | Físico | 15 (API 35), MagicOS 9 | 4 GB | 720 × 1600, letra del sistema al 130 % | Datos móviles (LTE) |
| **Moto g41** (`moto g41`), gama media de 2022 | Físico | 12 (API 31) | 4 GB | 1080 × 2400, letra del sistema al 130 % | Wi-Fi |

Son los mismos tres teléfonos del Sprint 2, para poder comparar.

## 2. Procedimiento

1. En cada teléfono se instaló el **mismo APK**: `vinilos-debug.apk` del release v3.0.0. Su huella SHA-256 coincide con la publicada en el release.
2. El **arranque en frío** se midió primero, con `adb shell am start -W` tres veces y forzando el cierre de la app antes de cada medición. Se hace antes de conectar el Profiler, porque forzar el cierre lo desconecta.
3. Con el **Android Studio Profiler** (*View Live Telemetry*) y el grabador de pantalla del teléfono activos, se recorrieron las doce historias contra el backend compartido:

   | Historia | Qué se hizo |
   | :--- | :--- |
   | HU01 y HU02 | Catálogo como visitante: desplazamiento, búsqueda, filtro por género y detalle de álbumes |
   | HU03 y HU04 | Artistas con sus filtros, detalle de un músico y de una banda |
   | HU05 y HU06 | Coleccionistas, búsqueda y detalle de Manolo Bellon |
   | Perfil | Cambio a coleccionista desde el chip de perfil |
   | HU07 | Crear un álbum de prueba |
   | HU08 | Agregarle un track |
   | HU09 | Comentar y calificar el álbum |
   | HU10 | Marcar un artista como favorito y verlo en el detalle del coleccionista |
   | HU11 | Agregar un álbum a la colección |
   | HU12 | Agregar músicos a la banda Queen |

4. Mientras tanto se muestreó cada ~1 s, desde `/proc` del proceso, la **memoria residente (RSS)** y el **% de CPU** de la app. El reloj del teléfono se registró al empezar, para alinear la serie con el video.
5. Al empezar y al terminar se guardaron dos reportes de Android:
   - `dumpsys meminfo`: memoria total (PSS) y *heap* Java.
   - `dumpsys gfxinfo`: cuadros totales y cuadros lentos. Se reinicia al empezar, así que cuenta solo la sesión.
6. La **red** se midió de dos formas:
   - con el registro de OkHttp del APK de depuración, que da el número de peticiones;
   - con `dumpsys netstats`, que da los bytes enviados y recibidos por la app y no depende del registro del sistema.

Para HU12 se crearon en el backend los cuatro integrantes de Queen (Freddie Mercury, Brian May, Roger Taylor y John Deacon) con `POST /musicians`. Hasta entonces el único músico, Rubén Blades, ya era integrante de la única banda, así que no había a quién agregar.

## 3. Resultados por dispositivo

### 3.1 Huawei Y9 2019 (físico)

**Video de YouTube:** https://youtu.be/Mx2CxwVwpm8

![CPU y memoria por historia en el Huawei Y9 2019](images/perfilamiento/s3-huawei-y9-2019-cpu-memoria.svg)

**Android Studio Profiler (*View Live Telemetry*) de la misma sesión.** El Profiler arrancó unos segundos antes que el video.

![Línea de tiempo del Android Studio Profiler en el Huawei Y9 2019](images/perfilamiento/s3-huawei-y9-2019-profiler-timeline.png)

Cómo leer la captura:
- **Arriba:** `MainActivity` activa durante toda la sesión. Cada círculo es un toque.
- **LIVE_CPU:** la línea punteada es el número de hilos de la app (unos 78). Se estabiliza tras la primera carga y no crece con la navegación.
- **MEMORY:** la memoria apilada por tipo se mantiene entre unos 150 y 215 MB. Al final queda en 214,7 MB: Java 15 MB, nativa 40 MB y gráficos 74 MB. Los gráficos pesan más por las portadas.
- **Papeleras:** cada ícono es una recolección de basura, seguida de una caída de la memoria.

| Historia | Tramo del video | CPU promedio | CPU máxima | Memoria al entrar | Memoria al salir | Memoria máxima |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| HU01–02 | 0:02–0:15 | 73 % | 148 % | 151 MB | 219 MB | 228 MB |
| HU03 | 0:15–0:24 | 48 % | 99 % | 229 MB | 251 MB | 251 MB |
| HU04 | 0:24–0:30 | 77 % | 99 % | 249 MB | 253 MB | 253 MB |
| HU05 | 0:30–0:34 | 38 % | 71 % | 253 MB | 251 MB | 254 MB |
| HU06 | 0:34–0:42 | 55 % | 96 % | 254 MB | 262 MB | 272 MB |
| Perfil | 0:42–0:52 | 28 % | 75 % | 262 MB | 256 MB | 286 MB |
| HU07 | 0:52–2:12 | 24 % | 152 % | 240 MB | 221 MB | 250 MB |
| HU08 | 2:12–2:37 | 37 % | 114 % | 222 MB | 156 MB | 222 MB |
| HU09 | 2:37–2:48 | 22 % | 66 % | 158 MB | 151 MB | 165 MB |
| HU11 | 2:48–3:00 | 18 % | 57 % | 149 MB | 153 MB | 153 MB |
| HU10 | 3:00–3:09 | 43 % | 85 % | 153 MB | 201 MB | 202 MB |
| HU12 | 3:09–3:25 | 27 % | 86 % | 195 MB | 194 MB | 202 MB |

La memoria de la tabla es la RSS del proceso. El % de CPU es sobre un núcleo, así que puede pasar de 100 % cuando la app usa varios. Los tramos se verificaron con la hora de cada `POST` del registro de OkHttp: crear el álbum cae en 2:09, el track en 2:34, el comentario en 2:46, la colección en 2:59, el favorito en 3:06 y el músico en 3:16.

| Medida de la sesión completa | Valor |
| :--- | :--- |
| Arranque en frío (3 mediciones) | 2,33 s · 1,87 s · 2,02 s, promedio **2,07 s** (Sprint 2: 1,87 s) |
| Memoria total (PSS) al inicio y al final | 66 MB → 214 MB |
| *Heap* Java al final | 15 MB, de 384 MB permitidos |
| Cuadros | 2751 cuadros: mediana de 17 ms, percentil 90 de 30 ms, **55 % lentos** (Sprint 2: 41 %) |
| Peticiones HTTP | **22** en las doce historias: 16 GET y 6 POST |
| Red | 3,6 MB recibidos y 0,18 MB enviados |
| Cierres inesperados y ANR | Ninguno |

**Análisis**
- **Picos de CPU:** coinciden con la carga de portadas en los listados (HU01 a HU04) y con guardar el álbum (HU07, 1:40). Entre toques la CPU vuelve a valores bajos: la interfaz no queda ocupada mientras la red responde.
- **Memoria:** sube al recorrer los listados con imágenes y **baja al salir de las pantallas**. Por ejemplo, de 222 a 156 MB en HU08, tras una recolección de basura que se ve en el Profiler. Al terminar está por debajo del máximo de la sesión, así que no hay crecimiento sostenido.
- **Caché:** 22 peticiones para doce historias. Al volver a una pantalla ya visitada, la app no repite la consulta: `/albums` se pidió tres veces: al entrar, después de crear el álbum y al volver al catálogo después de HU11. Cada detalle de álbum se pidió una sola vez.
- **Fluidez:** el 55 % de cuadros lentos **supera el umbral de 50 %**, y repite el valor de una primera sesión que se descartó porque el cable USB se desconectó (54,9 %). Se midió con el grabador de pantalla y el Profiler activos, que compiten por la GPU de un teléfono de 2019, y con la letra al 130 %. La mediana de 17 ms está apenas por encima de los 16,7 ms de un cuadro a 60 Hz: muchos cuadros quedan justo en el límite y la app se siente fluida en el video. El recorrido del Sprint 3 tiene más hojas inferiores con animación y teclado (HU08 a HU12) que el del Sprint 2.

### 3.2 Honor X5d (físico)

**Video de YouTube:** https://youtu.be/NI53CRKL420

![CPU y memoria por historia en el Honor X5d](images/perfilamiento/s3-honor-x5d-cpu-memoria.svg)

**Android Studio Profiler (*View Live Telemetry*) de la misma sesión.**

![Línea de tiempo del Android Studio Profiler en el Honor X5d](images/perfilamiento/s3-honor-x5d-profiler-timeline.png)

La captura muestra los toques a lo largo de los cuatro minutos y picos cortos de CPU al cargar cada pantalla. La memoria sube en el primer minuto con el catálogo y las portadas, y luego se mantiene por debajo de 256 MB con recolecciones de basura periódicas.

| Historia | Tramo del video | CPU promedio | CPU máxima | Memoria al entrar | Memoria al salir | Memoria máxima |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| HU01–02 | 0:34–1:06 | 65 % | 173 % | 173 MB | 235 MB | 235 MB |
| HU03 | 1:06–1:10 | 6 % | 20 % | 235 MB | 236 MB | 236 MB |
| HU04 | 1:10–1:24 | 48 % | 73 % | 237 MB | 265 MB | 265 MB |
| HU05 | 1:24–1:30 | 15 % | 44 % | 259 MB | 263 MB | 267 MB |
| HU06 | 1:30–1:42 | 40 % | 70 % | 268 MB | 272 MB | 283 MB |
| Perfil | 1:42–1:50 | 40 % | 102 % | 272 MB | 265 MB | 280 MB |
| HU07 | 1:50–2:46 | 19 % | 99 % | 249 MB | 251 MB | 252 MB |
| HU08 | 2:46–3:06 | 28 % | 136 % | 249 MB | 255 MB | 260 MB |
| HU09 | 3:06–3:38 | 16 % | 59 % | 250 MB | 250 MB | 253 MB |
| HU11 | 3:38–3:49 | 44 % | 112 % | 251 MB | 262 MB | 264 MB |
| HU10 | 3:49–3:55 | 11 % | 46 % | 271 MB | 266 MB | 271 MB |
| HU12 | 3:55–4:01 | 28 % | 57 % | 267 MB | 259 MB | 267 MB |
| Cierre | 4:01–4:19 | 12 % | 69 % | 263 MB | 246 MB | 266 MB |

Los primeros 34 s del video son la bienvenida.

| Medida de la sesión completa | Valor |
| :--- | :--- |
| Arranque en frío (3 mediciones) | 2,02 s · 1,67 s · 1,74 s, promedio **1,81 s** |
| Memoria total (PSS) al inicio y al final | 95 MB → 164 MB |
| *Heap* Java al final | 20 MB, de 384 MB permitidos |
| Cuadros | 2794 cuadros: mediana de 12 ms, percentil 90 de 32 ms, **9 % lentos** (Sprint 2: 26 %) |
| Red | 2,35 MB recibidos y 0,13 MB enviados, por datos móviles. MagicOS no deja ver el registro de OkHttp, así que no hay conteo de peticiones. |
| Cierres inesperados y ANR | Ninguno |

**Análisis**
- **Picos de CPU:** el mayor (173 %) está en el catálogo, al cargar las portadas. En los formularios (HU07 y HU09) la CPU promedio baja a 16–19 %: escribir no genera trabajo extra.
- **Memoria:** se estabiliza alrededor de 250–270 MB desde HU04 y no crece con las historias de escritura. Al cerrar baja a 246 MB.
- **Fluidez:** el 9 % de cuadros lentos es el mejor resultado de los dos teléfonos y mejora el 26 % del Sprint 2 en el mismo equipo.

### 3.3 Moto g41 (físico)

**Video de YouTube:** https://youtube.com/shorts/_a5WI6LKjgo

![CPU y memoria por historia en el Moto g41](images/perfilamiento/s3-moto-g41-cpu-memoria.svg)

**Android Studio Profiler (*View Live Telemetry*) de la misma sesión.**

![Línea de tiempo del Android Studio Profiler en el Moto g41](images/perfilamiento/s3-moto-g41-profiler-timeline.png)

La captura muestra la memoria por debajo de 192 MB en el Profiler durante toda la sesión, con recolecciones de basura frecuentes. Al final quedan 153,8 MB: Java 24 MB, nativa 64 MB y código 27 MB. La CPU de la app tiene picos cortos al cargar las pantallas y vuelve a valores bajos entre toques.

| Historia | Tramo del video | CPU promedio | CPU máxima | Memoria al entrar | Memoria al salir | Memoria máxima |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| HU01–02 | 0:00–0:16 | 57 % | 171 % | 230 MB | 270 MB | 291 MB |
| HU03 | 0:16–0:22 | 32 % | 84 % | 283 MB | 328 MB | 328 MB |
| HU04 | 0:22–0:38 | 34 % | 66 % | 326 MB | 336 MB | 347 MB |
| HU05–06 | 0:38–0:56 | 47 % | 136 % | 330 MB | 302 MB | 358 MB |
| Perfil | 0:56–1:02 | 34 % | 62 % | 285 MB | 300 MB | 300 MB |
| HU07 | 1:02–1:46 | 28 % | 139 % | 305 MB | 282 MB | 305 MB |
| HU11 | 1:46–2:02 | 53 % | 111 % | 285 MB | 307 MB | 307 MB |
| HU08 | 2:02–2:14 | 24 % | 57 % | 304 MB | 294 MB | 304 MB |
| HU09 | 2:14–2:30 | 17 % | 48 % | 293 MB | 282 MB | 295 MB |
| HU10 | 2:30–2:40 | 32 % | 82 % | 282 MB | 334 MB | 339 MB |
| HU12 | 2:40–2:52 | 30 % | 59 % | 334 MB | 324 MB | 343 MB |

Los tramos se verificaron con la hora de cada `POST` del registro de OkHttp: crear el álbum cae en 1:44, la colección en 2:00, el track en 2:12, el comentario en 2:23 y el músico en 2:44. La RSS del Moto es más alta que en los otros teléfonos porque cuenta las bibliotecas compartidas del sistema que el proceso tiene mapeadas. La memoria propia de la app (PSS) es menor que la del Huawei.

| Medida de la sesión completa | Valor |
| :--- | :--- |
| Arranque en frío (3 mediciones) | 1,10 s · 1,07 s · 1,08 s, promedio **1,08 s** (Sprint 2: 1,15 s) |
| Memoria total (PSS) al inicio y al final | 68 MB → 153 MB |
| *Heap* Java al final | 24 MB, de 192 MB permitidos |
| Cuadros | 2904 cuadros: mediana de 28 ms, percentil 90 de 53 ms, **58 % lentos** (Sprint 2: 66 %) |
| Peticiones HTTP | **20** en las doce historias: 15 GET y 5 POST |
| Red | 2,21 MB recibidos y 0,11 MB enviados |
| Cierres inesperados y ANR | Ninguno |

**Análisis**
- **Arranque:** el más rápido de los tres teléfonos, con 1,08 s.
- **Memoria:** se mantiene entre unos 280 y 360 MB de RSS desde HU03 y no crece con las historias de escritura. El *heap* Java llega a 24 MB, muy lejos del límite de 192 MB de este teléfono.
- **Caché:** 20 peticiones para doce historias. Para HU10 no hubo `POST`: el artista ya era favorito desde la sesión del Huawei, y la app lo indicó sin volver a agregarlo, como pide PE-HU10-04.
- **Fluidez:** el 58 % de cuadros lentos **supera el umbral de 50 %**, aunque mejora el 66 % del Sprint 2 en el mismo teléfono. La mediana de 28 ms indica que este teléfono dibuja más lento que los otros dos con la letra al 130 % y el grabador y el Profiler activos. Ninguna pantalla se congeló ni hubo ANR.

## 4. Criterios de aceptación

| Criterio de la estrategia | Huawei Y9 2019 | Honor X5d | Moto g41 |
| :--- | :---: | :---: | :---: |
| Sin ANR ni cierres | ✅ | ✅ | ✅ |
| Arranque en frío menor a 5 s | ✅ 2,07 s | ✅ 1,81 s | ✅ 1,08 s |
| Menos del 50 % de cuadros lentos | ⚠️ 55 % | ✅ 9 % | ⚠️ 58 % |
| Sin crecimiento sostenido de memoria | ✅ | ✅ | ✅ |

**Fluidez.** Dos de los tres teléfonos superan el umbral de cuadros lentos:
- **Huawei: 55 %**, con una mediana de 17 ms;
- **Moto: 58 %**, con una mediana de 28 ms.

En los dos la mediana está cerca del límite de 16,7 ms por cuadro. Los dos se midieron con el grabador de pantalla y el Profiler activos, y con la letra al 130 %. Frente al Sprint 2, el Honor mejora de 26 % a 9 % y el Moto de 66 % a 58 %. En el Huawei sube de 41 % a 55 %, con un recorrido que suma cuatro historias con hojas inferiores y teclado.

## 5. Observaciones de la prueba real

- **Textos con letra grande.** Con la letra al 130 %:
  - En el Honor, el encabezado "Integrantes" de la banda se dibuja en vertical al lado de "+ Agregar músico", y "Cancelar" y "Canciones" se parten.
  - En el Moto, los chips de integrantes se parten: "Rubé / n B…", "Fre / ddi…", "Roge / r T…". Están documentados como observación en [Reportes de defectos § 2.6](Reportes-de-Defectos-Sprint-3#26-observación-otros-textos-con-letra-grande).
- **Quitar favoritos.** Un artista favorito no se puede quitar. No es un defecto, porque los criterios de HU10 solo piden agregar. Queda como [mejora futura de HU10](Pruebas-HU10#mejora-futura-quitar-un-artista-de-los-favoritos).
- **Cable USB.** En la primera sesión del Huawei el cable se soltó y el Profiler grabó solo 11 s. Esa sesión se repitió completa. Sus totales están en los datos crudos como referencia.

## 6. Datos crudos

Por cada teléfono se guardaron:
- las series de CPU y memoria;
- los reportes de `meminfo` y `gfxinfo` del inicio y del final;
- los arranques en frío;
- el tráfico de `netstats`;
- el registro de peticiones HTTP;
- el video de la sesión.

Las gráficas se generaron a partir de esas series. Los archivos `.asdb` del Profiler no se conservan: la evidencia del Profiler son las capturas de esta página.
