# 🤖 Exploración sistemática con Robo test — Sprint 3

Resultados de la **prueba de reconocimiento por exploración sistemática** de Vinilos con **Robo test de Firebase Test Lab**, según la [sección 7.2 de la estrategia de pruebas](Estrategia-de-Pruebas-Sprint-3#72-exploración-sistemática-robo-test).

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

---

## 1. Resultado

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

---

## 2. Cobertura de las historias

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

---

## 3. Hallazgos de accesibilidad

La pestaña **Accesibilidad** revisa cada pantalla visitada con las reglas de Accessibility Scanner. Estos son sus hallazgos y el análisis de cada uno:

| Hallazgo | Dispositivo | Dónde | Análisis |
| :--- | :--- | :--- | :--- |
| **Contraste del texto 2,52:1** en "Cancelar" y "Aceptar" (morado `#7C3AED` sobre `#2B2930`) | Pixel 3 | Selector de fecha del formulario de HU07 | **De la app.** El calendario toma el color primario del tema. El texto normal necesita al menos 4,5:1. |
| **Contraste del texto 4,42:1** en la etiqueta "PRO" | Pixel 3 | Opción "Entrar como coleccionista" de la bienvenida | **De la app.** Queda apenas por debajo de 4,5:1. |
| **Elementos táctiles de 40 × 40 dp** (30 avisos) | Pixel 3 | Días del selector de fecha de HU07 | Del componente de calendario de Material. El selector también permite escribir la fecha. |
| **Ajuste de texto** (9 grupos, prioridad informativa) | Medium Phone | Barra inferior, avatares y tarjetas | Textos que se podrían recortar con letra grande. Es el mismo tema que los defectos de letra grande [#123](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/123) y [#124](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/issues/124). |
| **Contraste de la imagen** (avisos) | Los dos | Ilustraciones de carga, portadas por defecto y fotos por defecto de artistas | Son decorativas y están ocultas para TalkBack. No transmiten información. |
| **Contraste del texto 1,04:1** en un nombre | Pixel 3 | Detalle de artista desplazado | Falso positivo: el texto estaba debajo del encabezado al desplazar, como advierte la misma herramienta. |

| Selector de fecha de HU07 |
| :---: |
| <img src="images/robo/pixel3-06-selector-fecha.jpg" width="220" alt="Selector de fecha con botones de bajo contraste"> |

---

## 4. Rendimiento durante el recorrido

La pestaña **Rendimiento** mide la app mientras Robo la usa. Solo el dispositivo físico entrega métricas:

| Métrica (Pixel 3) | Valor |
| :--- | :--- |
| Tiempo hasta la primera pantalla | 1,12 s |
| CPU de la app | Pico de 21 % |
| Memoria (PSS) | Promedio de 180 MB, pico de 263 MB |
| Red recibida | 4,7 MB en todo el recorrido, sobre todo portadas e imágenes |
| Red enviada | 0,26 MB |

El análisis de CPU y memoria por historia se hace con el perfilamiento en dispositivos físicos.

---

## 5. Conclusión

| Criterio de éxito de la estrategia | Resultado |
| :--- | :--- |
| Sin cierres ni ANR | ✅ Ninguno en 215 acciones y dos dispositivos |
| Las historias del visitante y del coleccionista aparecen en el recorrido | ✅ Las doce historias aparecen; Robo abrió los formularios de HU07, HU09 y HU11 |
| Los problemas de la prueba y de accesibilidad se analizan | ✅ Sin problemas de la prueba; los hallazgos de accesibilidad están en la sección 3 |

La exploración sistemática confirma la estabilidad de la app fuera de los escenarios con guion. También confirma que la validación de los formularios protege el backend de datos inválidos.

**Evidencia completa** (video, logcat, capturas de cada pantalla y grafo de rastreo): [reporte de Test Lab](https://console.firebase.google.com/project/vinilos-grupo12/testlab/histories/bh.9d88aec500246cb1/matrices/6511039744993254490). Para abrirlo hace falta acceso al proyecto de Firebase; las cifras y capturas de esta página salen de ese reporte.

---

Volver al [Sprint 3](Sprint-3#artefactos-de-prueba).
