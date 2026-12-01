# tu-confidente-os.# tu-confidente-os.

**Tu Confidente OS v6.5** es una arquitectura offline-first y de soberanía local centrada en **Bóveda B**, diseñada con cifrado en base de datos **SQLCipher 4**, protección de claves respaldada por **AndroidKeyStore**, sincronización P2P verificada y telemetría/alertas 100% locales sin dependencia de monitoreo cloud externo.

---

## Arquitectura General

El sistema separa el almacenamiento cifrado local, el control de integridad y rotación criptográfica, el transporte P2P y la observabilidad local en módulos desacoplados:

* **Núcleo y Bóveda B (`SQLCipher 4` + `AndroidKeyStore`):** almacén local cifrado donde `SovereignVaultHook` aplica las directivas `PRAGMA` requeridas en `postKey`. Las tablas críticas (`sovereign_sync_log`, `peer_device_trust`, `p2p_replay_nonces`, `local_metrics_alert_audit`) utilizan `WITHOUT ROWID, STRICT` y disparadores `WORM` (`BEFORE UPDATE` / `BEFORE DELETE` con `RAISE(ABORT, ...)`), permitiendo únicamente revocación lógica (`revoked: 0 -> 1`) en `peer_device_trust`.
* **Sincronización P2P Soberana (`SovereignP2PSyncManager`):** coordina intercambio entre pares con validación de confianza (`peer_device_trust`), verificación de integridad con hash `SHA-256`, firma digital `ECDSA P-256` (`SHA256withECDSA`), control anti-replay en `p2p_replay_nonces` y limpieza periódica mediante `ReplayNoncePurgeWorker`.
* **Métricas y Alertas 100% Locales:** evalúa rollups horarios (`HourlyMetricRollup`) sin servicios de monitoreo en la nube, registrando auditoría local y activando respuestas de contención o señales internas según severidad.
* **Rotación de KEK (Fase 4 — Bloque 4A):** coordina la verificación de integridad, rotación de claves y limpieza segura de buffers en memoria (`fill(0)`) mediante `DefaultKekRotationCoordinator`.

---

## Componentes Clave

### Bóveda B, Migraciones y Pruebas Instrumentadas
* `SovereignVaultCallback` y `SovereignVaultHook`: configuración de `PRAGMA` en `postKey` e imposición de políticas `WORM` y `STRICT`.
* Migración de esquema `v7 -> v8`: incorpora `local_metrics_alert_audit` (`WITHOUT ROWID, STRICT`) con disparadores `WORM` (`ABORT`).
* Pruebas instrumentadas (`androidTest`): `SovereignVaultInstrumentedTest` y `BovedaBMigrationTest` para validar `PRAGMA`, triggers `WORM`, revocación lógica (`0 -> 1`), inmutabilidad en `sovereign_sync_log` y migraciones.

### Evaluación, Despacho y Auditoría de Alertas Locales
* `LocalMetricsAlertEvaluator`: selecciona `p95EstMs` cuando está disponible (con respaldo a `sumValue` cuando es nulo) o `sumValue` según la métrica, evaluando comparaciones estrictas (`GT`) o inclusivas (`GTE`) contra `LocalAlertRule`.
* `LocalMetricsAlertDispatcher`: enruta alertas hacia `THROTTLE_TELEMETRY`, `EMIT_SIGNAL_EVENT` o `LOG_LOCAL_ONLY`.
* `SqlCipherLocalAlertAuditLogger`, `LocalAlertAuditEntity` y `LocalAlertAuditDao`: persisten el historial de alertas en `local_metrics_alert_audit` bajo `WORM`.
* `BroadcastLocalSignalBus`, `SignalWatcherAgent` e `IsolationAgent`: propagan eventos críticos (`SeverityLevel.CRITICAL`) hacia agentes locales de vigilancia y aislamiento.

### Contención de Telemetría y Workers Horarios
* `LocalTelemetryThrottleController` y `LocalMetricsRepository`: aplican ventanas de contención por métrica (`untilEpochMs`) devolviendo estados como `ACCEPTED`, `THROTTLED_SAMPLED` o `THROTTLED_DROPPED`.
* `HourlyRollupEvaluationWorker`, `HourlyRollupWorkerFactory`, `WorkerMetricsRecorder` y `WorkerAlertRules`: calculan rollups horarios, registran duración, intentos y reintentos de workers, y evalúan reglas como `worker_retries_total` y `worker_execution_duration_ms`.

---

## Compilación y Ejecución de Pruebas

Desde la raíz del proyecto Android / Gradle:

```bash
# Ejecutar pruebas unitarias locales (JUnit 5 / debug unit tests)
./gradlew testDebugUnitTest

# Compilar el paquete debug
./gradlew assembleDebug

# Ejecutar pruebas instrumentadas en dispositivo o emulador conectado
./gradlew connectedAndroidTest
