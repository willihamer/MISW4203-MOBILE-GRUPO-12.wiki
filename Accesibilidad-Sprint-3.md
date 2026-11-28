# Accesibilidad de Vinilos · HU01 a HU12

La revisión de HU01 a HU09 partió de `9214260`, con HU09 integrada en `develop`. HU10 a HU12 se revisaron después, cuando llegaron a `main`; sus resultados están en [HU10 a HU12](#hu10-a-hu12). Las pruebas se ejecutaron en un emulador Medium Phone con Android API 37, orientación vertical y densidad de 420 dpi. Accessibility Scanner se ejecutó con fuente al 100 % y TalkBack con fuente al 150 %. Los datos de álbumes, artistas y coleccionistas provenían de un servidor local.

| Historias | Diagnóstico inicial | Comprobación posterior |
|---|---|---|
| HU01 y HU03 · Catálogos de álbumes y artistas | Los filtros tenían 36 dp de alto. «Álbumes» se partía dentro de la palabra al ampliar la fuente. | Los filtros tienen un mínimo de 48 dp. Scanner dejó de señalar su área táctil. El título y el rol del coleccionista se leen completos al 150 %. |
| HU02 y HU04 · Detalles de álbum y artista | Scanner estimó un contraste de 2,99:1 en el enlace al artista desde el álbum. | El enlace usa un violeta claro. El detalle del álbum obtuvo cero observaciones en la captura posterior. En el detalle de banda persisten avisos en imágenes y elementos de tamaño fijo. |
| HU05 y HU06 · Coleccionistas | Scanner señaló el contraste de los avatares y la posible omisión del rol en el control de perfil. | El control expone el nombre completo y el rol. En la lista de coleccionistas quedaron avisos de escalado de los avatares y de la barra inferior. |
| HU07 · Crear un álbum | Al guardar datos vacíos, el foco terminaba en «Volver». | El foco pasa a «Nombre del álbum». TalkBack identifica el campo y lee «Este campo es obligatorio». |
| HU08 · Agregar una pista | El foco permanecía en «Agregar». Scanner estimó un contraste de 3,43:1 en el botón. | El foco pasa al nombre de la pista y TalkBack lee el error. Scanner dejó de señalar el contraste del botón. |
| HU09 · Comentar un álbum | El foco permanecía en «Publicar». Scanner estimó un contraste de 2,65:1 en el botón. | Si faltan ambos datos, el foco pasa a la calificación. Si ya hay una estrella, pasa a la reseña y TalkBack lee «Este campo es obligatorio». Scanner registró cero observaciones en el formulario inicial y en el estado con errores. |

## Comparación en el emulador

Las imágenes muestran la versión inicial a la izquierda y la corregida a la derecha.

![Catálogo al 150 %. El título y el rol del perfil caben en la nueva cabecera.](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/accesibilidad-sprint-3/catalogo.png)

![Validación de HU09 con una estrella y la reseña vacía. El foco cambia de Publicar al campo de reseña y TalkBack muestra el error.](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/accesibilidad-sprint-3/comentario.png)

## Recorrido transversal con Accessibility Scanner

La [exportación de Accessibility Scanner](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/accesibilidad-sprint-3/scanner-api37.zip) contiene la captura y las mediciones de cada pantalla.

El recorrido posterior generó 16 informes y 65 observaciones acumuladas. Varias corresponden al mismo elemento en pantallas distintas. En esas 16 capturas se registraron 28 avisos de escalado de texto, 15 de contraste de imágenes, 10 de contraste de texto, 7 de posible texto sin exponer y 5 de descripciones de elementos. La [línea base](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/accesibilidad-sprint-3/scanner-linea-base.zip) contenía 26 capturas, con una selección distinta de estados.
## Revisión de los avisos de HU07 y HU08

| Caso | Reproducción y corrección | Resultado |
|---|---|---|
| HU07 · Validaciones al crear un álbum | Con perfil de coleccionista, abrir **Crear álbum**, guardar con los campos vacíos y desplazarse hasta **Género**. Cada etiqueta indica ahora si el campo es obligatorio. El error visible también se expone en el campo que lo originó. El avatar de la cabecera admite que las iniciales crezcan y conserva un mínimo de 36 dp. | En una captura individual con el formulario quieto, Scanner pasó de señalar el avatar a **0 sugerencias**. Al 150 %, TalkBack puso el foco en **Nombre del álbum**, identificó el campo como obligatorio y leyó el error en español. |
| HU08 · Nombre y duración de la pista | Abrir un álbum como coleccionista, entrar en **Agregar track** y enviar el formulario vacío. Se sustituyeron el asterisco y la insignia repetida por una etiqueta que indica la obligatoriedad. Se aclaró el texto de ejemplo. | Con el acceso flotante de Android superpuesto, la grabación estimó 3,64:1 en el campo de nombre. Con el acceso flotante retirado, Scanner devolvió **0 sugerencias** en la captura individual del formulario inicial. La grabación del estado con errores también tuvo **0 sugerencias**. TalkBack llevó el foco al nombre y leyó el motivo. |

### Comprobación del contraste

Las muestras proceden de capturas PNG del emulador a 1080 × 2400. Las coordenadas se cuentan desde la esquina superior izquierda. Se comparó un píxel del interior de una letra con el fondo próximo mediante la relación de luminancias relativas.

| Elemento | Texto | Fondo | Relación |
|---|---|---|---:|
| HU07 · Error de género | `#FFA5A5` en (404, 1246) | `#0A0A14` en (404, 1297) | 10,48:1 |
| HU08 · Ejemplo del nombre | `#C4C4D4` en (111, 1664) | `#32323E` en (111, 1710) | 7,34:1 |

En HU07, Scanner asoció la etiqueta «Nombre del álbum» al campo de la portada en un fotograma del desplazamiento. La revisión se repitió una vez detenida la pantalla y con el botón flotante fuera del formulario. La grabación y las capturas individuales se conservan para distinguir ambos resultados.

| Evidencia | HU07 | HU08 |
|---|---|---|
| Diagnóstico inicial | [Informe](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/accesibilidad-sprint-3/HU07-antes.txt) · [Captura](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/accesibilidad-sprint-3/HU07-antes.png) | [Informe](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/accesibilidad-sprint-3/HU08-antes.txt) · [Captura](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/accesibilidad-sprint-3/HU08-antes.png) |
| Formulario y resultado individual de Scanner | [Formulario](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/accesibilidad-sprint-3/HU07-final.png) · [Aviso previo del avatar](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/accesibilidad-sprint-3/HU07-scanner-avatar.png) · [Resultado final](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/accesibilidad-sprint-3/HU07-scanner-estatico.png) | [Formulario](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/accesibilidad-sprint-3/HU08-formulario.png) · [Resultado final](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/accesibilidad-sprint-3/HU08-scanner-estatico.png) |
| TalkBack con fuente al 150 % | [Captura](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/accesibilidad-sprint-3/HU07-talkback.png) · [Foco y lectura](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/accesibilidad-sprint-3/HU07-talkback.txt) | [Captura](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/accesibilidad-sprint-3/HU08-talkback.png) · [Foco y lectura](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/accesibilidad-sprint-3/HU08-talkback.txt) |

La [grabación de Scanner de seis pantallas](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/accesibilidad-sprint-3/Scanner-HU07-HU08.zip) incluye el desplazamiento de HU07 y los estados inicial y con errores de HU08. Las comprobaciones se limitan a los estados indicados y al emulador API 37 en vertical. En otros recorridos siguen abiertos los avisos en portadas de sustitución y en controles de tamaño fijo.


## HU10 a HU12

La revisión partió de `f151e83`, la versión de `main` con las doce historias. Se mantuvieron el emulador, la orientación y las fuentes de la revisión anterior. Los datos provenían del backend desplegado en Cloud Run y no se envió ningún formulario válido, para no modificar los datos compartidos. Las correcciones se integraron en el [PR #142](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/142).

TalkBack se recorrió con el teclado del emulador. Su salida se tomó del registro detallado de TalkBack, con la voz del sistema en inglés: por eso los roles y estados que agrega el lector («Button», «selected») aparecen en inglés, mientras que los textos de la app están en español.

| Historias | Diagnóstico inicial | Comprobación posterior |
|---|---|---|
| HU10 · Agregar artistas favoritos | El área táctil y la confirmación por Snackbar cumplían. TalkBack repetía el estado: «Favorito. Está en mis favoritos». | La descripción del botón ya dice la acción o el estado. TalkBack lee «Está en mis favoritos» y, si no es favorito, «Agregar a mis favoritos». |
| HU11 · Agregar un álbum a la colección | El foco pasaba al precio con su error. El error aparecía en el globo de `EditText.error`, que con fuente al 150 % tapaba la ayuda del campo; Scanner lo señaló como elemento de tamaño fijo. Las opciones de estado se leían sin la etiqueta «Estado» y el botón del detalle se leía «Mi colección», sin la acción. | El error del precio se muestra debajo del campo, como en HU07 a HU09, y Scanner registró **0 sugerencias** en la hoja con errores. TalkBack lee «Error: Selecciona un estado. List for Estado (obligatorio)» y «Agregar a mi colección». |
| HU12 · Agregar músicos a una banda | Al 150 %, el título «Integrantes» se partía en «Integ / rante / s». El botón de envío se veía «Agregar a l…» incluso al 100 %. TalkBack decía «selected. Seleccionado» en cada músico elegido y no anunciaba «Ningún músico coincide con la búsqueda.». | El título se lee completo y el botón «Agregar músico» pasa a dos líneas. El botón de envío dice «Agregar» y la hoja ya muestra el nombre de la banda. TalkBack dice «Seleccionado. Check box. John Deacon» y anuncia la búsqueda sin resultados. |

Las hojas de HU11 y HU12 y el detalle del álbum obtuvieron **0 sugerencias** de Scanner en sus demás estados. En los detalles de artista, Scanner repitió los avisos que ya tenía el detalle de banda: el contraste de la imagen de sustitución, la altura fija de la barra superior y el ancho fijo de las tarjetas de álbum.

### Comparación en el emulador

Las imágenes muestran la versión inicial a la izquierda y la corregida a la derecha.

![Detalle de Queen al 150 %. «Integrantes» se partía en tres líneas y ahora se lee completo.](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/accesibilidad-sprint-3/integrantes.png)

![Hoja de HU11 con errores al 150 %. El globo del precio tapaba la ayuda y ahora el error aparece debajo del campo.](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/accesibilidad-sprint-3/coleccion.png)

![Hoja de HU12 al 100 %. El botón «Agregar a l…» pasa a decir «Agregar».](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/accesibilidad-sprint-3/agregar-musico.png)

### Avisos de la exploración sistemática

La [exploración con Robo test](Resultados-de-Pruebas-Sprint-3#r3-hallazgos-de-accesibilidad) señaló dos contrastes de texto que pertenecen a la app. Se corrigieron en el mismo PR y se midieron con el método de la [comprobación del contraste](#comprobación-del-contraste).

| Elemento | Antes | Corrección | Después |
|---|---:|---|---:|
| HU07 · «Cancelar» y «Aceptar» del selector de fecha | 2,52:1 | El selector usa `ThemeOverlay.Vinilos.DatePicker`, con el acento `vn_primary_light` (`#D2BBFF`) sobre `#2B2930` | 8,40:1 |
| Bienvenida · Etiqueta «PRO» | 4,42:1 | La etiqueta usa `vn_secondary_light` (`#A5F3FC`) | 8,28:1 |

Los días del selector de fecha siguen midiendo 40 × 40 dp, porque así los dibuja el componente de Material. El campo también permite escribir la fecha.

| Evidencia | Antes | Después |
|---|---|---|
| Accessibility Scanner | [Capturas e informes de diez pantallas](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/accesibilidad-sprint-3/Scanner-HU10-HU12-antes.zip) | [Hoja de HU11 con errores](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/accesibilidad-sprint-3/Scanner-HU11-despues.zip) |
| TalkBack con fuente al 150 % | [Foco y lectura](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/accesibilidad-sprint-3/HU10-HU12-talkback-antes.txt) | [Foco y lectura](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/accesibilidad-sprint-3/HU10-HU12-talkback-despues.txt) |

## Pruebas de regresión

Versión verificada en el commit [6d49e9c](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/commit/6d49e9c). Pasaron las 118 pruebas unitarias y Android lint finalizó sin incidencias. En API 37 pasaron los 6 casos instrumentados de HU07, los 7 de HU08 y los 7 de HU09. Las pruebas de los formularios de álbum y pista comprueban el error que Android expone en el campo al lector de pantalla. [Resultado de Espresso](https://raw.githubusercontent.com/wiki/willihamer/MISW4203-MOBILE-GRUPO-12/evidencias/accesibilidad-sprint-3/espresso-api37.txt)

En la primera ejecución, un caso de HU08 agotó el tiempo al cerrar la actividad después de agregar la pista. La repetición completa se ejecutó con las animaciones del emulador desactivadas y los 20 casos aprobaron.

Para HU10 a HU12, la rama del [PR #142](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/pull/142) pasó las 173 pruebas unitarias y Android lint finalizó sin incidencias. En API 37, la suite completa de Espresso aprobó 86 de 90 casos en la primera ejecución. Los 4 que fallaron, 2 de HU05, 1 de HU09 y 1 de HU11, aprobaron al repetir sus clases: 23 de 23. La prueba de HU11 comprueba ahora el error en línea y el que el campo expone al lector de pantalla, como las de HU07 y HU08.
