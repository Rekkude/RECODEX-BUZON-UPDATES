# Changelog — RECODEX-BUZÓN

## [4.8.1] - 2026-12-18
### Estabilización, Rendimiento OpenGL/CPU, UX Codex y Paridad OTA
- **Inicialización OpenGL y CPU en reposo (`windows/src/main.rs`, `windows/src/ui/mod.rs`, `windows/src/worker.rs`):**
  - Limpieza inmediata del framebuffer OpenGL a `#10141D` al construir la ventana, marco oscuro Win32 (`DWMWA_USE_IMMERSIVE_DARK_MODE`) y traslado de `reconciliar_calendario_todas_empresas()` fuera del constructor UI.
  - Reducción de CPU en reposo de `2.81%` a **`0.000%–0.078%`** (UI abierta) y **`0.000%`** en modo bandeja `--minimized` (`23.8 MiB` WS) mediante caché de telemetría, coalescencia de recargas SQLite y suspensión de temporizadores inactivos.
  - Icono oficial RECODEX en ventana y bandeja (`tray.rs`), reemplazo de los `38` `small_button` por componentes estilizados (`btn_primary` / `btn_secondary` / `btn_danger`), glifo pintado de estado en barra lateral y ajuste responsive (`540×420` mínimo) para `1024×768` y `1366×768`.
- **Paridad OTA Windows y Android (`4.8.1` / `versionCode = 481`):**
  - Corregido `AppUpdater.CURRENT_VERSION` (`4.7.0` -> `4.8.1`) e implementados los 3 modos OTA configurables en Android (`OtaMode`: `Solo notificar`, `Descargar y preguntar`, `Automático`) con persistencia Wi-Fi en `SyncWorker` y `MainActivity`, además de ejecución en segundo plano de `DescargarYSolicitar` / `Automatico` con verificación de conexión medida en Windows (`es_conexion_medida_windows`).
  - Añadida tarjeta de sincronización progresiva en Android durante `syncing` para evitar mostrar estado vacío mientras la consulta está activa.

## [4.7.0] - 2026-12-18
### Renovación Integral — Windows UI & Non-Blocking Engine
- **Eliminación total de congelamientos (`windows/src/ui/mod.rs`, `worker.rs`, `main.rs`):**
  - Eliminadas todas las llamadas `self.rt.block_on(...)` del hilo gráfico; detalle documental, descargas individuales/por lote y renderizado PDF se ejecutan vía canales Tokio cancelables por `req_id`.
  - Apertura inmediata del panel derecho con información local y estado discreto en segundo plano; respuestas tardías ya no sobrescriben documentos seleccionados posteriormente.
  - Protección de instancia única Win32 (`Local\RECODEX_BUZON_UI_SINGLE` / `TRAY_SINGLE`) evitando procesos duplicados al restaurar desde la bandeja.
- **Interfaz Windows renovada:**
  - Barra lateral compacta con logotipo RECODEX y acceso directo a **Buzón**, **Calendario**, **Seguimiento**, **Empresas**, **Ajustes** e indicador en vivo.
  - Tarjetas completamente clicables, menú contextual funcional, contorno dorado exclusivo del documento más reciente global (`ultima_notificacion_id`), atajos de teclado (`Ctrl+F`, `↑/↓`, `Enter`, `Esc`, `Ctrl+1..5`) y eliminación de clonación por frame de `visor_doc`.
- **Visor PDF nativo ligero bajo demanda (`windows/src/pdf_viewer.rs`):**
  - Renderizado mediante `Windows.Data.Pdf.PdfDocument` sin dependencias pesadas, zoom continuo (`Ctrl + rueda`), ajuste al ancho, desplazamiento, **Guardar como**, **Abrir carpeta** y liberación de textura al cerrar.

## [4.6.0] - 2026-12-18
### Agregado y Corregido — RECODEX LIVE STATUS
- **Estado en vivo reactivo (`StateFlow` en Android, `set_notifier` + `request_repaint` en Rust/Windows):**
  - Eliminado `remember(...)` estático en `MainActivity.kt`; cabecera y panel **Estado en vivo · SUNAT** reaccionan inmediatamente vía `SunatStatusMonitor.metrics` y `liveProgress` sin realizar solicitudes extra a SUNAT.
  - Muestra servicio consultado, página, tiempo transcurrido, estado parcial, salud de sesión SOL (`Sesión SOL válida`, `Sesión expirada (renovando)`, `Credenciales inválidas`), antigüedad de medición (`hace Xs/Xm`, marcando >30 min como `Medición antigua`), separación de `Respuesta` vs `Sync completa` y cuenta regresiva real (`en Xs`).
- **Prevención de bloqueo permanente `HALF_OPEN`:**
  - `HalfOpenGuard` en Rust y `releaseHalfOpenProbe` en `finally` en Android + lease de seguridad de `45 s`.
- **Reintento individual de buzón, UX limpia y entidades HTML:**
  - Acción individual en el panel para reintentar solo `Buzón de notificaciones` o `Buzón de mensajes` respetando `Retry-After`.
  - Eliminado el spinner de carga superpuesto sobre los mensajes (`PullToRefreshBox(indicator = {})`).
  - Migración `BuzonDb` v8 para limpiar entidades HTML (`&oacute;`, `&deg;`, etc.) en asuntos históricos almacenados.

## [4.5.0] - 2026-12-18
### Corregido y Mejorado — Connectivity Engine V2
- **Desacoplamiento de buzones y prioridad tributaria (`SyncCoordinator.kt`, `SunatClient.kt`, `core/src/sunat.rs`):**
  - `Buzón de notificaciones` (`tipoMsj=2`) se consulta primero y de forma independiente de `Buzón de mensajes` (`tipoMsj=1`); la falla o latencia alta (ej. 21.8 s) de un buzón ya no bloquea al otro.
- **Coordinador único, checkpoints por página y cola persistente de alertas (`BuzonDb.kt` v7, `SyncCoordinator.kt`, `SyncWorker.kt`, `MainActivity.kt`):**
  - Sincronización manual, periódica y por recuperación de red unificadas en `SyncCoordinator` con lock por empresa.
  - Guardado transaccional página a página en `notificaciones`, estado de reanudación en `sync_checkpoints` (con reconciliación de página 1) y cola `cola_notificaciones` para que documentos detectados en sincronizaciones parciales o manuales no pierdan su alerta.
- **Preservación de sesiones y errores tipados (`SunatException`, `SunatError`):**
  - Sesiones válidas se conservan ante `Timeout`, `DNS`, `TLS`, `HTTP 500/503`, `429` y cambios de red; solo se renuevan ante `SESION_EXPIRADA` o `CREDENCIALES`.
  - Timeouts separados: conexión `10 s`, lectura `25 s` (`30 s` en Mensajes) y límite total `90 s` por buzón.
- **Circuit Breaker real (`CLOSED` / `OPEN` / `HALF_OPEN`), `NetworkMonitor` y telemetría 30d (`status.rs`, `NetworkMonitor.kt`, `BuzonDb.kt`):**
  - Sonda única `HALF_OPEN`, respeto exacto de `Retry-After`, `NetworkMonitor` reactivo a `NET_CAPABILITY_VALIDATED` y cambios `Wi-Fi ↔ Datos móviles ↔ VPN`, ocultamiento de reintentos vencidos, `--%` sin muestras y persistencia compactada de 30 días (`telemetry_30d`) con desglose `TTFB / Descarga / Parse / SQLite`.

## [4.4.0] - 2026-12-18
### Agregado
- **Motor de reconexión inteligente (`NetworkMonitor.kt`, `SyncWorker.kt`, `core/src/status.rs`, `windows/src/worker.rs`):**
  - Detección nativa de cambios de red en Android (`ConnectivityManager.NetworkCallback` + `NET_CAPABILITY_VALIDATED` + transporte `Wi-Fi` / `Datos móviles` / `VPN` / `Ethernet`) con disparo controlado en `WorkManager` al recuperar conexión.
  - Detección de reanudación tras suspensión en Windows (`Instant::now()` delta > 120 s) para sincronización inmediata.
  - Circuit breaker por servicio SUNAT, backoff exponencial con jitter, respeto de `Retry-After` y separación estricta entre fallos locales (`SinInternetLocal`), credenciales inválidas y saturación/indisponibilidad de SUNAT (`429` / `5xx`).
- **Monitor SUNAT Status sin tráfico adicional (`MainActivity.kt`, `windows/src/ui/mod.rs`):**
  - Indicador de conexión clicable en Windows (**● SUNAT**) y Android (`Monitoreo activo · Red`) que muestra estado por servicio, latencia, tasa de éxito, último HTTP, próximo reintento y barras de historial reciente usando únicamente telemetría de sincronizaciones normales.

### Corregido
- **Entidades HTML visibles en asuntos (`SunatClient.kt`):** decodificación de `&oacute;`, `&deg;`, `&ntilde;` y entidades numéricas/porcentuales al ingerir `desAsunto` en Android.

## [4.3.0] - 2026-12-18
### Mejorado y Corregido
- **Motor documental universal (`SunatClient.kt`):**
  - Eliminada la concatenación sin encabezados en respuestas JSON genéricas; `renderJsonObjeto` + `humanizarClave` preservan las etiquetas oficiales (`Comprobantes emitidos`, `Comprobantes anulados`, `Periodo tributario`, `Importe total`, etc.) y conservan los valores `0` con su significado.
  - Extracción automática de tablas HTML (`<table>` / `<th>`) tanto en mensajes HTML directos como dentro de campos JSON o arreglos JSON (`RHE`, `FE`, `SIRE`, `RCE`/`RVIE`).
- **Detección completa de adjuntos (`core/src/sunat.rs`, `SunatClient.kt`):**
  - Eliminado el filtro restrictivo `indMensaje == 1 || 2` en `listAttach` tanto en Rust como en Android para no omitir constancias, anexos ni archivos informativos con otros indicadores.
  - Extracción de enlaces HTML dentro de cadenas JSON escapadas (`\"` / `%22`).
- **Visor PDF multitáctil continuo en Android (`PdfViewerDialog.kt`):**
  - Desplazamiento vertical continuo entre páginas (`LazyColumn`), pinch-to-zoom continuo con dos dedos centrado en el punto focal (`centroid`), doble toque en el punto seleccionado (`1x ↔ 2.4x`), arrastre horizontal fluido, ocultar/mostrar barras al tocar y re-renderizado en alta resolución (`renderTier = 1/2/3`) al ampliar.
  - Renderizado exclusivo de páginas visibles bajo `Mutex`, reciclaje inmediato de `Bitmap` al salir del viewport (`DisposableEffect`) y cierre seguro de `PdfRenderer`.

## [4.2.1] - 2026-12-17
### Corregido y Mejorado
- **Calendario mensual exacto de 7 columnas (`MainActivity.kt`, `windows/src/ui/mod.rs`):**
  - Cuadrícula mensual interactiva (`L M M J V S D`) con navegación entre meses y años, abriendo directamente en el mes actual.
  - Día actual destacado en **dorado** (`#D4A73A`) y fechas con próximos vencimientos destacadas en **azul** (`#3B82F6`).
  - Selector de empresa en encabezado y pestañas **Próximas** (orden ascendente desde hoy), **Hoy**, **Seleccionado**, **Pendientes**, **Historial** (más reciente primero) y **Recordatorios**.
  - Tarjetas simplificadas sin botones repetidos (`Presentado`, `Pend. pago`, `Pagado` movidos al detalle modal al pulsar la tarjeta), separando **Declaración IGV–Renta**, **PLAME** y **SIRE — RCE y RVIE** como obligaciones independientes (`calendar.rs`, `TaxCalendar.kt`).
  - Configuración de régimen tributario y Buen Contribuyente trasladada a la pestaña **Empresas**.
- **Auditoría de contadores (`BuzonDb.kt` v6):** limpieza única en migración de filas históricas (>30 días) que quedaron marcadas como `es_nuevo = 1` en versiones anteriores, preservando alertas pendientes (`confirmado_local = 0`) y documentos recientes.

## [4.2.0] - 2026-12-17
### Agregado
- **Calendario Tributario Inteligente (`core/src/calendar.rs`, `TaxCalendar.kt`, `db.rs`, `BuzonDb.kt`):**
  - Cronograma oficial SUNAT 2026 completo (RS N.° 281-2022/SUNAT y Ley N.° 31940) para los 10 dígitos finales del RUC (`0–9`), **Buenos Contribuyentes / UESP**, **Obligaciones Mensuales** (IGV, Renta, PLAME, Nuevo RUS), **SIRE (RVIE / RCE)** y **Renta Anual 2025** (General y MYPE/PN).
  - Cálculo 100% local en SQLite sin consultas adicionales a SUNAT y soporte de actualización remota independiente mediante `calendar.json` firmado con Ed25519.
  - 7 estados de seguimiento (`Próximo vencimiento`, `Vence hoy`, `Fecha vencida sin verificar`, `Marcado como presentado`, `Presentación verificada`, `Pendiente de pago`, `Pago verificado`), sin marcar cumplimiento automático al vencer la fecha.
  - Integrado en **Seguimiento** (Windows y Android) con contorno dorado para vencimiento inmediato (`0–1` d), naranja para próximos (`2–7` d) y rojo para vencidos sin verificar.
  - Alertas agrupadas en Android (`SyncWorker.despacharAlertasCalendarioLocal`) a `7`, `3`, `1` y `0` días antes del vencimiento.

### Corregido
- **Regla de novedades tras desconexión (`BuzonDb.kt`):** eliminada la restricción arbitraria de 30 días en `guardarNotificacionesLote`; cualquier documento detectado por primera vez tras completar la línea base se marca como `es_nuevo = 1` aunque haya ocurrido durante una desconexión prolongada.

## [4.1.0] - 2026-12-17
### Mejorado
- **Contadores globales exactos y separación histórico/nuevo (`BuzonDb.kt`, `MainActivity.kt`):**
  - Migración SQLite (`v4`) con `contarResumenGlobal()` sobre toda la base local (evitando contar únicamente los primeros 50 ítems) y filtros directos desde los tres KPIs (`Empresas`, `Nuevos`, `Urgentes`).
  - Los documentos con fecha anterior a 30 días no se marcan automáticamente como `es_nuevo = 1` durante reconciliaciones posteriores a la línea base.
- **Cronología precisa y contorno dorado exclusivo (`MainActivity.kt`, `windows/src/ui/mod.rs`):**
  - Agrupación cronológica en Android por **Hoy**, **Ayer**, **Esta semana** y **Fechas anteriores**.
  - Destacado con contorno dorado discreto (`#D4AF37`) exclusivamente en el último documento recibido (sin animaciones).
- **Centro de notificaciones, acciones rápidas y resumen diario (`BuzonDb.kt`, `MainActivity.kt`, `SyncWorker.kt`, `windows/src/ui/mod.rs`):**
  - Centro de alertas persistente desde el icono superior (`listarCentroAlertas`) con acciones **Abrir**, **Posponer 1h** y **Confirmar**.
  - Favoritos (`★`), etiquetas personalizadas y notas internas persistidas en SQLite (`toggleFavorito`, `guardarNotaYEtiqueta`); pulsación larga (`combinedClickable`) en Android y menú contextual (`context_menu`) en Windows.
  - Resumen diario local configurable por hora en `Ajustes`, generado exclusivamente desde SQLite (`0` consultas a SUNAT).

## [4.0.0] - 2026-12-17
### Mejorado
- **Rediseño visual RECODEX-BUZÓN en Android (`MainActivity.kt`):**
  - Logo vectorial propio de sobre con indicador de verificación (`RecodexEnvelopeLogo`), encabezado **RECODEX** y subtítulo **BUZÓN**, iconos superiores de alertas (con badge activo) y sincronización (`RecodexSyncIcon`).
  - Indicador en tiempo real de monitoreo activo (`Monitoreo activo` / `Sincronizando` / `Reconectando`) y última sincronización.
  - Tres tarjetas KPI reales (`Empresas`, `Nuevos`, `Urgentes`), buscador integrado con menú de filtros (`Filtros`), sección `Recientes` con selector de año (`Año: Todos`), agrupación cronológica (`Hoy`, `Este mes`, `Anteriores`) y tarjetas documentales compactas con contador de archivos.
- **Optimización extrema de tráfico de datos (`SunatClient.kt`, `SyncWorker.kt`):**
  - Persistencia cifrada de sesión (`SunatCookieJar` protegido con `CryptoKeystore` AES-GCM en Android Keystore + Base64) entre ejecuciones de `WorkManager` para evitar re-autenticaciones OAuth2 redundantes.
  - Compresión `gzip` (`GZIPInputStream` explícito con medición de bytes en cable) en consultas JSON `listNotiMenPag`.
  - Bloqueo single-flight por empresa (`tryAcquireCompanySync`) en `SyncWorker` y primer plano.
  - Telemetría de tráfico sanitizada visible en `Ajustes → Estado del monitoreo` (`KiB` y cantidad de solicitudes).
- **Windows (`V4.0.0`):** conserva el monitor residente en bandeja en **`18.18 MiB`** Working Set y **`4.52 MiB`** de memoria privada (`0%` CPU en reposo).

## [3.9.0] - 2026-12-17
### Mejorado
- **Descargas PDF y documentos SUNAT en Android (`SunatClient.kt`, `MainActivity.kt`):**
  - Reutilización de sesión (`sessionPool` por `empresaId`) con renovación automática ante `SESION_EXPIRADA`.
  - Decodificación HTML previa al sanitizar nombres de enlaces (corrigiendo nombres como `aqu_iacute_.pdf` y priorizando nombres descriptivos o `Content-Disposition` RFC 5987 `filename*=`/`filename=`).
  - Detección por firma binaria para PDF (`%PDF-`), ZIP (`PK\x03\x04`) y XML (`<?xml`), diferenciando enlaces web HTML de consulta (`ENLACE_WEB_HTML`), errores HTTP (`404`/`410`) y ausencia de aplicación externa.
  - Tarjetas compactas de archivos adjuntos en lugar de botones sobredimensionados.
- **Visor PDF nativo en Android (`PdfViewerDialog.kt`):**
  - Pinch-to-zoom con dos dedos (`1x–4x`), doble toque (`1x ↔ 2.2x`), desplazamiento libre, toque simple para ocultar/mostrar controles, re-renderizado en alta resolución al hacer zoom (`> 1.35x`), ajuste ancho/página, rotación `90°`, compartir (`ACTION_SEND`) y apertura externa (`ACTION_VIEW`).
- **Gestos, Pull-to-Refresh y Single-Flight (`AndroidManifest.xml`, `MainActivity.kt`, `SunatClient.kt`):**
  - Habilitado retroceso predictivo (`android:enableOnBackInvokedCallback="true"`) y `BackHandler` para regresar desde detalle o pestañas secundarias al Buzón.
  - `PullToRefreshBox` en el listado del Buzón sin limpiar documentos locales y bloqueo single-flight (`tryAcquireCompanySync`) por empresa.
- **Monitor Windows (`V3.9.0`):** conserva la arquitectura Win32 en bandeja con `18.14 MiB` Working Set y `5.19 MiB` de memoria privada (`0%` CPU en reposo).

## [3.8.0] - 2026-12-17
### Mejorado
- **Arquitectura ultraligera en bandeja para Windows (`windows/src/main.rs`, `windows/src/ui/mod.rs`):** separación lógica dentro del único EXE portable entre el monitor residente en bandeja (`--minimized`, bucle nativo Win32 `GetMessageW` + `SetTimer` + Tokio `worker_threads(1)`, sin inicializar `eframe`/OpenGL/`atio6axx.dll`) y la ventana gráfica bajo demanda. Al minimizar a bandeja, la memoria privada baja de `109.64 MiB` a **`5.32 MiB`** (`-95.1%`), el Working Set de `126.05 MiB` a **`23.33 MiB`** (`-81.5%`), los hilos de `20` a **`9`**, los handles de `412` a **`289`** y la CPU en reposo se mantiene en **`0%`**.
- **Visor PDF Android (`PdfViewerDialog.kt`):** agregados ajuste a página completa vs. ajuste al ancho (`Página` / `Ancho`) y rotación en incrementos de `90°` (`Rotar`), conservando límites adaptativos de píxeles, `DisposableEffect` para reciclar `Bitmap` y zoom `1x–3x`.
- **Descarga documental SUNAT (`sunat.rs`):** decodificación RFC 5987 `filename*=` en `Content-Disposition`, detección case-insensitive de `<!doctype` HTML de error y reconocimiento de firmas binarias ZIP (`PK\x03\x04`).

## [3.7.1] - 2026-12-17
### Mejorado
- **Recuperación de descargas OTA interrumpidas (`updater.rs`, `AppUpdater.kt`):** soporte real de reanudación mediante `HTTP Range: bytes=<offset>-` (`206 Partial Content`) con archivos `.part` y `.part.meta` verificados por versión y SHA-256, conservando el progreso ante cortes de red en Windows y Android.
- **Reemplazo portable y reinicio automático en Windows (`updater.rs`):** reintentos seguros (`10` ciclos) al sustituir `RECODEX-BUZON.exe`, respaldo `.bak` con rollback automático ante fallo y relanzamiento limpio.
- **Posposición persistente en Android (`MainActivity.kt`, `SyncWorker.kt`):** el botón «Después» guarda `update_snooze_version` para evitar avisos repetidos en segundo plano para la misma versión.

## [3.7.0] - 2026-12-17
### Agregado
- **Clasificación documental SUNAT en 17 familias (`classifier.rs`, `DocumentClassifier.kt`):** clasificación conservadora compartida entre Windows y Android (`Cobranza coactiva`, `Embargos y medidas cautelares`, `Órdenes de pago`, `Resoluciones de multa`, `Fiscalización / verificación`, `Requerimientos`, `Esquelas y citaciones`, `Cartas inductivas e inconsistencias`, `Fraccionamiento / aplazamiento`, `Devoluciones / compensaciones`, `Declaraciones y pagos`, `Comprobantes de pago electrónicos`, `Libros y registros electrónicos`, `Expediente / trámite`, `Inscripción y ficha RUC`, `Beneficios y exoneraciones`, `Comunicación general`), con elevación de prioridad al inspeccionar adjuntos, extracción estricta de números de expediente (`EXPEDIENTE`) y revisión manual explícita ante documentos sin clasificar.
- **Visor PDF endurecido y con gestión de memoria (`PdfViewerDialog.kt`):** renderizado en `Dispatchers.IO`, límites adaptativos de píxeles (`750_000` en baja RAM / `1_500_000` estándar), reciclaje explícito de `Bitmap` al cerrar (`DisposableEffect`), manejo seguro de `OutOfMemoryError` y PDFs protegidos/corruptos con reintento, zoom `1x–3x`, navegación entre páginas y apertura externa.
- **Verificación Ed25519 universal en Android (`AppUpdater.kt`):** verificación criptográfica mediante BouncyCastle (`Ed25519Signer`) compatible con Android 8 a 16 (API 26–35), validación de `packageName` antes de invocar el instalador del sistema y caché verificada de manifiesto (`updater.rs`).

### Corregido
- **Workflow CI (`.github/workflows/ci.yml`):** omisión de la prueba online SUNAT en runners sin credenciales (`-- --skip test_sunat_diagnostico_y_detalle_real`) y ejecución unificada de `gradle testReleaseUnitTest assembleRelease --no-daemon`.
- **Prueba OTA local (`updater.rs`):** versión de prueba desacoplada de la versión instalada (`99.0.0`) para evitar fallos en futuras publicaciones.

## [3.6.0] - 2026-12-17
### Agregado
- **Compatibilidad universal Android (`DeviceCompatibility.kt`):** detección por APIs oficiales de fabricante, modelo, versión Android, ABI, estado de permisos de notificación, canales silenciados, restricciones de batería/segundo plano y conectividad; recomendaciones específicas para Samsung One UI, Honor/Huawei (MagicOS/EMUI, incluido Honor 50), Xiaomi/Redmi/POCO (MIUI/HyperOS), OPPO/Realme/OnePlus, Motorola, Pixel y Android estándar mostradas únicamente cuando existe riesgo de restricción.
- **Centro «Estado del monitoreo» en Ajustes (Android):** muestra monitoreo activo, notificaciones permitidas, canales deshabilitados, última sincronización, próxima consulta estimada, perfil energético (`Ahorro 45m`, `Equilibrado 15m`, `Personalizado 15–180m`), conectividad, restricciones y botones «Probar aviso» y «Comprobar red».
- **Notificaciones universales y privacidad (`SyncWorker.kt`, `NotificationActionReceiver.kt`):** 7 canales independientes (`recodex_info`, `recodex_importante`, `recodex_urgente`, `recodex_critico`, `recodex_recordatorios`, `recodex_conexion`, `recodex_updates`), agrupación por empresa, acciones rápidas (`Confirmar`, `Posponer 1h`, abrir buzón) y opción para ocultar información tributaria en pantalla de bloqueo (`VISIBILITY_PRIVATE`).
- **Verificación OTA end-to-end (`updater.rs`):** prueba reproducible contra servidor HTTP local (`200 OK` + firma Ed25519 + `ETag` + `304 Not Modified` + payload PE `MZ`).

## [3.5.0] - 2026-12-17
### Corregido
- **Sincronización completa e incremental en Android (`BuzonDb.kt`, `SunatClient.kt`, `MainActivity.kt`):** corregido el bug que marcaba `linea_base_completada=1` tras guardar la primera página (`25` ítems) y corregida la condición `endPage > 0 && page >= endPage` para completar todas las páginas históricas antes de establecer la línea base.
- **Decodificación completa de descripciones:** soporte de entidades HTML doblemente escapadas (`aqu&amp;iacute;` → `aquí`) y codificación porcentual (`Cr%26%23233;dito` → `Crédito`), eliminación de separadores `|` en párrafos normales y omisión de ruido técnico (`Sistema: 0`) tanto en Rust (`doc_parser.rs`) como en Android (`SunatClient.kt`).
- **Actualizador verificable (`updater.rs`, `AppUpdater.kt`):** nunca informa «Ya tienes la versión más reciente» ante errores de red, HTTP 404 o firmas inválidas; agrega soporte **ETag / If-None-Match (`304 Not Modified`)** y distingue `Available`, `UpToDate`, `Cached` y `Error`.

### Agregado
- **Visor documental independiente de pantalla completa en Android:** reemplaza el diálogo modal por una pantalla completa adaptable con tablas reales (`TablaEstructurada`), alternancia Estructurado/Original, adjuntos/PDF y recordatorios rápidos conservando búsqueda y posición de lista al volver.
- **Notificaciones dedicadas de actualización:** canal independiente `recodex_updates` en Android (abriendo `Ajustes` al pulsar) y aviso único por versión en Windows con tono discreto.

## [3.4.0] - 2026-12-17
### Corregido
- **Conexión Android (`SunatClient.kt`):** reemplazo de `CookieManager`/`HttpCookie.parse` por `SunatCookieJar` RFC-compatible (soporta `Domain=.sunat.gob.pe`, `SameSite=None`, `HttpOnly` y rutas), `Accept-Encoding: identity` para F5 BIG-IP ASM WAF, extracción completa de campos ocultos `<input>` en `loginMenuSol` y `Accept: application/json` en `listNotiMenPag`.
- **Estados reales de sincronización (`MainActivity.kt`):** cierre garantizado `try/finally { syncing = false }` para evitar bloqueos infinitos en «Sincronizando con SUNAT», progreso por etapas y guardado progresivo de la primera página.
- **Consistencia energética Android:** descripción dinámica en `Ajustes` acorde al perfil seleccionado (`Ahorro 45 min` / `Equilibrado 15 min`), ocultamiento de detalles técnicos en `Avanzado` y botón de prueba de notificaciones.

### Agregado
- **Identidad gráfica oficial RECODEX-BUZÓN:**
  - Windows: icono multi-resolución (`16, 24, 32, 48, 64, 128, 256` px) incrustado en recursos PE del EXE (`winresource`) y bandeja del sistema.
  - Android: icono adaptativo vectorial (`ic_launcher`, `ic_launcher_round`, monocromático), icono monocromático de notificación (`ic_stat_buzon`) e iconos vectoriales propios en barra de navegación (eliminando letras `B/S/E/A` y morados genéricos).
- Pruebas contractuales Android (`SunatCookieAndUpdaterTest.kt`) para `SunatCookieJar` y comparación de versiones.

## [3.3.0] - 2026-12-17
### Agregado
- **Actualizador automático verificado (Windows y Android):**
  - Canal público independiente en `https://github.com/Rekkude/RECODEX-BUZON-UPDATES` con manifiesto firmado mediante **Ed25519** y verificación **SHA-256** (sin tokens privados en las aplicaciones).
  - Comprobación automática al iniciar (con caché de 24 h), verificación periódica cada 24 h integrada en el planificador existente, consulta manual en `Configuración → Actualizaciones` y punto indicador discreto junto al icono de configuración.
  - Descarga por streaming con progreso real, cancelación, respaldo preventivo de SQLite antes de actualizar, opción «Actualizar ahora», «Actualizar al cerrar» (Windows), «Recordarme después» y opción «Solo WiFi» (Android con `FileProvider` y `versionCode = 330`).
- **Interfaz responsive perfeccionada:**
  - Separador central ajustable mediante arrastre en vista dividida de Windows, ajuste automático de textos (`wrap()`), tablas con desplazamiento horizontal contenido y conservación de filtros/página/scroll al redimensionar.
  - Validación visual en Windows (`1040×679` y `740×540`) y soporte `imePadding()` / `FileProvider` en Android.

## [3.2.0] - 2026-12-17
### Corregido
- Motor de interpretación documental estructurado (`core/src/doc_parser.rs`) con parser HTML5 (`scraper`): elimina `<style>`, `<script>`, CSS y etiquetas técnicas, conservando tablas, listas, encabezados y enlaces.
- Corrección de falsos positivos en extracción de identificadores (p. ej. `Doc: 336699;font-family`) mediante `es_identificador_documental_valido`.
- Adaptador estructurado para mensajes JSON de SUNAT como «Vencimiento del Registro de Compras y Ventas» (`tbodyCompras`, `tbodyVentas`, `periodo`, `sistema`, `razonSocial`), presentados en tablas limpias en lugar de JSON crudo.
- Motor de descargas seguro en Windows y Android (`descargar_adjunto` / `descargarArchivo`): seguimiento de redirecciones HTTP `301`/`302`/`303`/`307`/`308` (hasta 6 saltos), resolución de enlaces relativos, detección de redirección a login con renovación automática de sesión, prevención de bucles, descarga por streaming a `.part` y validación de `Content-Type`/bytes mágicos sin inventar extensiones `.pdf` sobre enlaces de consulta.

### Agregado
- Nuevo visor documental integrado de 8 secciones con vista dividida en pantallas amplias (≥ 920 px), modo maximizado, búsqueda interna con resaltado, vista «Original legible» para auditoría, estados de descarga y descarga por lotes.
- Sistema persistente de **Seguimiento y Recordatorios** (`recordatorios` en SQLite): accesos rápidos (`15 min`, `1 h`, `3 h`, `Mañana`, `Próx. semana`), fecha/hora personalizada, repetición (`Una vez`, `Diaria`, `Semanal`), notas internas, recuperación tras reinicio sin duplicados y pestaña dedicada (`Hoy`, `Próximos`, `Vencidos`, `Completados`, `Cancelados`).
- Configuración individual por empresa (`empresa_config` en SQLite): monitoreo activo/pausado, intervalo personalizado, alcance Notificaciones/Mensajes, prioridad mínima, sonidos y alerta por desconexión.
- Configuración general categorizada (`General`, `Sincronización`, `Notificaciones`, `Sonido`, `Seguimiento`, `Almacenamiento`, `Avanzado`) con limpieza de caché y restablecimiento de valores predeterminados.
- Paridad **Android V3.2** (`versionCode = 320`, `versionName = "3.2.0"`): pestaña `Seguimiento`, recordatorios persistentes en `WorkManager` + `BuzonDb` v3, configuración por empresa, parser estructurado de Compras/Ventas y descargas con redirecciones HTTP 301/302.

## [3.1.0] - 2026-12-17
### Corregido
- Ordenamiento cronológico real mediante `fecha_orden` (`YYYY-MM-DD HH:MM:SS`) en Windows y Android, evitando que documentos históricos (2018) aparezcan antes de los recientes.
- Recuperación completa de documentos en `obtenerDetalleNotiMen`: además de `listAttach`, ahora extrae y resuelve enlaces HTML internos `<a href="...">` dentro de `msjMensaje` (p. ej. Constancia de Imputación) y plantillas `indTexto == 3`, con deduplicación SHA-256.
- Eliminación del límite fijo de 25 páginas en la primera sincronización completa (paginación reanudable hasta 500 páginas por tipo) y sincronización incremental posterior.
- Limpieza de falsas alertas históricas heredadas de V2/V3 sin eliminar documentos ni confirmaciones locales legítimas, y eliminación de ventanas modales bloqueantes invasivas.
- Corrección de mojibake UTF-8 (`NotificaciÃ³n` → `Notificación`) en búsquedas y visualización.

### Agregado
- Buscador instantáneo **SQLite FTS5** (`notificaciones_fts`) con normalización inteligente (sin tildes, mayúsculas ni guiones: `0230022817128` encuentra `023-002-2817128`).
- Virtualización paginada de resultados (50 registros/página) con filtros persistentes por año dinámico, mes, rango de fechas, accesos rápidos (`Hoy`, `7 días`, `30 días`, `90 días`, `Este mes`, `Este año`), empresa, estado SUNAT/local y adjuntos.
- Inteligencia documental determinista (`extraer_inteligencia_documental`): extracción de expediente, resolución, orden de pago, importe, periodo tributario y documentos relacionados por expediente.
- Control granular de sonido: volumen maestro inicial 25%, volumen independiente por prioridad, vista previa de tonos cálidos y silenciamiento por empresa.
- Registro AUMID `RECODEX.Buzon.V3` en Windows para notificaciones Toast nativas y descarga por lotes de todos los adjuntos de una notificación.
- Paridad **Android V3.1** (`versionCode = 310`): orden cronológico, filtro de año dinámico, búsqueda normalizada sin guiones, extracción de enlaces HTML internos, sincronización incremental y perfiles energéticos (`Ahorro 45m` / `Equilibrado 15m`).

## [3.0.0] - 2026-12-17
### Corregido
- Parámetros reales de `obtenerDetalleNotiMen` (`codigoMensaje`, `tipoMsj` y cabecera `X-Ruc`) y descarga oficial de adjuntos mediante `bajarArchivo/{codArchivo}/{anexo}/{sistema}/{ruc}`.
- Validación de contenido en descargas (detección de HTML/JSON de error disfrazado de PDF y saneamiento estricto de nombres de archivo).
- Línea base en la primera sincronización para evitar tormentas de notificaciones con documentos históricos.

### Agregado
- Estructura monorepositorio (`core/`, `windows/`, `android/`, `docs/`, `.github/workflows/`).
- Visor integrado de documentos y PDF en Windows con advertencia previa cuando abrir el documento puede marcarlo como leído en SUNAT.
- Máquina de estados persistente de 9 estados por empresa y cola de salida transaccional en SQLite (`cola_notificaciones`).
- Alerta tras >15 min sin conexión (una vez por incidente) y confirmación discreta al restablecerse.
- Sonidos suaves, breves y no estridentes con horario silencioso y bloqueo de reproducción simultánea.
- Aplicación nativa **Android** (Kotlin + Jetpack Compose + WorkManager + Android Keystore + PdfRenderer + puente JNI a `recodex_buzon_core`).

## [2.0.0] - 2026-12-17
- Corrección de pre-login SUNAT (`MenuInternet.htm` -> `redirect(...)` OAuth2 y `http1_title_case_headers`).
- Rediseño minimalista inspirado en RECODEX-AI Native Studio (`820 × 620`, 2 secciones, 0% CPU en reposo).

## [1.0.0] - 2026-12-17
- Versión inicial portable en Rust x64 con DPAPI, SQLite WAL, bandeja del sistema y clasificador local.
