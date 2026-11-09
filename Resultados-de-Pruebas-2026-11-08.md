# Resultados de pruebas — 8 de noviembre de 2026

Rama evaluada: `feature/HU05-listado-coleccionistas`, basada en `develop` (`8c24798`). Versión evaluada: [`e27b993`](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/commit/e27b993948a30ebc781b75c4a7718cca33092f98).

## Alcance y entorno

Se incorporan el listado de coleccionistas, búsqueda, estados de carga, vacío y error con reintento y navegación por identificador. Se comprueba la correspondencia del nombre y el correo del coleccionista seleccionado.

Dispositivo: Medium Phone, Android API 37, emulador de 1080 × 2400 px. Las pruebas anteriores de álbumes, artistas y perfiles consultan BackVynils por HTTPS; HU05 y los escenarios de error de álbumes usan MockWebServer. La aplicación mantiene `minSdk` 24.

## Resultados

| Comprobación | Resultado | Evidencia |
| --- | --- | --- |
| Compilación debug | Correcta | [SHA-256 del APK](evidencias/pruebas/2026-11-08/apk-sha256.txt) |
| Pruebas unitarias | 71 casos, 0 fallos y 0 errores; 9 casos nuevos de coleccionistas | [Casos por clase](evidencias/pruebas/2026-11-08/unitarias.json) |
| Espresso HU05 | 8 casos satisfactorios en la ejecución individual y en la suite completa | [Inventario HU05](Pruebas-HU05) |
| Regresión Espresso API 37 | 37 casos, 0 fallos y 0 errores: 29 existentes y 8 nuevos | [Reporte JUnit](evidencias/pruebas/2026-11-08/espresso-api37.xml) |
| Lint debug | 0 errores, 40 advertencias | [Diagnósticos](evidencias/pruebas/2026-11-08/lint.json) |

Las advertencias de lint incluyen dependencias, atributos usados desde versiones superiores, recursos sin uso y recomendaciones de presentación. No impiden la compilación. El informe enlazado conserva los diagnósticos individuales.

## Recorrido con el backend compartido

Se instaló el APK y se recorrió visitante → Coleccionistas → Jaime Monsalve → volver al listado. Se comprobaron los nombres y correos de Manolo Bellon y Jaime Monsalve, y la correspondencia entre el registro seleccionado y el destino. El backend devuelve dos coleccionistas; el prototipo ilustra cinco registros de ejemplo.

<img src="images/pruebas/2026-11-08/hu05-listado-api37.png" width="260" alt="Listado de coleccionistas con datos reales"> <img src="images/pruebas/2026-11-08/hu05-seleccion-api37.png" width="260" alt="Nombre y correo del coleccionista seleccionado">

## Reproducción

Con un emulador conectado y Java configurado:

```powershell
.\gradlew.bat --no-daemon assembleDebug testDebugUnitTest lintDebug connectedDebugAndroidTest --max-workers=2
```

Resultado de la ejecución completa: `BUILD SUCCESSFUL in 3m 22s`. El reporte Espresso registra `tests="37" failures="0" errors="0" skipped="0"`. La marca de tiempo del reporte usa UTC; corresponde al 8 de noviembre en GMT-5.

## Cobertura pendiente

Esta ejecución valida API 37. Las versiones API 24 y 27, dispositivos físicos, desempeño y accesibilidad con TalkBack no se han vuelto a evaluar para HU05. Los resultados históricos de HU01 a HU04 en otras versiones se conservan en su informe original y no acreditan esta nueva funcionalidad.

Volver a [artefactos del Sprint 2](Sprint-2#artefactos-de-prueba).
