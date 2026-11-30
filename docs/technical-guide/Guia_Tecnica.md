# Guía técnica de Jobsy (resumen)

**Jobsy** ejecuta y administra procesos en Linux desde una CLI. Un daemon recibe órdenes, ejecuta cada trabajo como proceso independiente, captura `stdout`/`stderr` y conserva el historial en SQLite.

> **Aviso:** los documentos de diseño (ADR-008/009/010) describen TCP con mTLS como *propuesta*, mientras que el registro de limitaciones indica que TCP ya existe pero **sin TLS**.

---

## 1. Requisitos

- Linux con `/proc` y almacenamiento local (referencia: Ubuntu 26.04 en WSL2, Python 3.14.4; mínimo declarado 3.10, no verificado).
- Solo biblioteca estándar; `setuptools>=64` solo para construir.
- Linux nativo, otras distros y Windows nativo no están certificados.

## 2. Arquitectura

```text
CLI → socket Unix (o TCP v1) → DaemonServer → JobManager → Scheduler → Executor → proceso
                                                  └→ JobRepository (SQLite)
```

| Componente | Función |
| --- | --- |
| `src/client/cli.py` | Interfaz de línea de comandos (transporte local Unix y remoto TCP v1). |
| `src/daemon/config.py` | Configuración y validación del daemon (cola, socket Unix y acceso remoto). |
| `src/daemon/dispatcher.py` | Despacho de solicitudes validadas del protocolo v1 hacia `JobManager` con errores sanitizados. |
| `src/daemon/executor.py` | Ejecución de procesos, grupos de proceso y gracia de cancelación. |
| `src/daemon/job_manager.py` | Gestión del ciclo de vida y estados de los trabajos. |
| `src/daemon/job_repository.py` | Almacenamiento persistente e integridad de los registros de trabajos. |
| `src/daemon/job.py` | Modelo de datos y metadatos. |
| `src/daemon/logger.py` | Registro de eventos, correlación y sanitización de bitácoras. |
| `src/daemon/persistence.py` | Gestión de persistencia, sesiones y recuperación del daemon. |
| `src/daemon/process_identity.py` | Identificación y verificación de procesos Linux. |
| `src/daemon/recovery.py` | Recuperación y reconciliación del estado de los trabajos tras un reinicio. |
| `src/daemon/scheduler.py` | Planificación de trabajos, gestión de cola y control de ejecuciones concurrentes. |
| `src/daemon/server.py` | Servicio daemon, socket IPC local, listener remoto y apagado controlado. |
| `src/daemon/remote_server.py` | Listener TCP remoto del protocolo v1 con control de redes y límites de conexión. |
| `src/protocol/endpoint.py` | Validación y resolución de rutas del socket Unix. |
| `src/protocol/messages.py` | Enmarcado binario, validación de sobres/payloads y respuestas del protocolo v1. |
| `src/protocol/validation.py` | Validación estructural de argumentos, sin autorización ni sanitización de shell. |
| `src/protocol/job_ids.py` | Presentación de IDs cortos y resolución de prefijos únicos. |


**Orden de locks:** `Condition` (JobManager) → repositorio → SQLite. I/O de procesos y red va fuera del lock.

## 3. Uso

Seis ejecutables (dentro del venv): `jobsy`, `execute`, `list`, `status`, `cancel`, `jobsy-daemon`. `output` y `health` son subcomandos de `jobsy`.

```bash
jobsy-daemon                    # iniciar servicio
jobsy run -- sleep 20           # o: execute sleep 20
jobsy list [--status RUNNING] [--full-id]
jobsy status ID
jobsy output ID
jobsy cancel ID
jobsy health
```

- No hay shell: pipes, redirecciones y comodines requieren `bash -c ...`.
- `ID` = UUID completo o prefijo único de 8–32 hex. La CLI muestra 8 caracteres; en scripts usar UUID completo (`--full-id`).
- Códigos de salida del cliente: `0` ok, `1` error de validación/servicio, `2` sintaxis. Que `execute` devuelva 0 no implica que el trabajo terminó: usar `status`.
- Con acceso remoto: `jobsy --host IP --port PUERTO <subcomando>` (o `JOBSY_HOST`/`JOBSY_PORT`).
- `list`, `status` y `cancel` pueden chocar con comandos del sistema: usar `jobsy <subcomando>`.

## 4. Configuración del daemon

| Opción | Predeterminado | Regla |
| --- | --- | --- |
| `--max-running` | 3 | ≥ 1 (procesos principales) |
| `--queue-capacity` | 100 | ≥ 0 |
| `--data-dir` | `~/.local/state/jobsy` | Cambiarlo selecciona otra base, no migra |
| `--socket-path` | `/tmp/jobsy.sock` | Absoluta, ≤ 107 bytes, padre existente |
| `--cancel-grace` | 2.0 s | > 0 y ≤ 60 |
| `--listen-host`, `--allow-cidr` | — | Solo IP privada/loopback/link-local; sin `0.0.0.0`, `::` ni `/0` |
| `--max-remote-connections` / `--max-connections-per-ip` | 8 / 2 | Rango 1–64 |

- Valores fijos al arrancar; sin recarga ni archivo de configuración.
- El cliente lee `JOBSY_SOCKET_PATH`; el daemon **no**: ambos deben usar la misma ruta explícitamente.
- Verificar nombres exactos de las opciones de red en `config.py`.

## 5. Estados

`QUEUED`, `RUNNING`, `SUCCEEDED`, `FAILED`, `CANCELED` (los tres últimos son terminales, sin vuelta atrás).

| Evento | Resultado |
| --- | --- |
| `Popen` exitoso | QUEUED → RUNNING |
| Error de lanzamiento | QUEUED → FAILED |
| Cancelación (antes o durante) | → CANCELED (se conserva aunque el proceso salga con 0) |
| Código 0 / ≠ 0 o error de captura | RUNNING → SUCCEEDED / FAILED |
| Recuperación: QUEUED sin intención | → CANCELED |
| Recuperación: proceso ausente confirmado | → FAILED (`exit_code` desconocido) |

Una solicitud rechazada por cola llena no deja trabajo registrado.

## 6. Concurrencia y cancelación

- Se admite con reserva libre o al final de la cola; si ambas están llenas → `QUEUE_FULL`.
- **Invariantes:** procesos activos ≤ reservas ≤ `max-running`; esperando ≤ `queue-capacity`; cada ID se despacha una sola vez; un trabajo cancelado antes de lanzarse nunca corre.
- FIFO = orden de lanzamiento, no de finalización.
- **Cancelar:** primero se confirma en SQLite, luego se señala. `SIGTERM` al grupo propio → espera `--cancel-grace` → `SIGKILL`. La reserva se libera solo tras recolectar el proceso, así que cancelar no libera el slot al instante.
- **Apagado** (`SIGINT`/`SIGTERM`): cierra admisión, cancela pendientes, da 5 s a los activos y cancela el resto. Los 5 s no son una cota total.
- El límite cuenta procesos principales, no descendientes.

## 7. Persistencia y recuperación

- SQLite esquema v1, `journal_mode=DELETE`, `synchronous=EXTRA`. Cada transición se confirma **antes** de publicarse en memoria y de responder éxito.
- Base corrupta o de versión incompatible → error; **nunca** se reemplaza por una vacía.
- `flock` exclusivo sobre `daemon.lock`: un solo daemon por `--data-dir`.
- Al arrancar: no reejecuta nada; identifica procesos por `boot_id` + PID + ticks de inicio (nunca solo PID) y nunca envía señales a PIDs históricos.
- Si hay incertidumbre (proceso vivo, identidad incompleta, caída entre intención y `Popen`) → `RecoveryBlocked`, el servicio no arranca y **no hay override manual**.
- Se pueden perder salidas que seguían en RAM o pipes al caer el daemon.
- Si SQLite falla en ejecución, se bloquean admisión y despacho.

## 8. Protocolos

### IPC local (Unix)
JSON UTF-8, una solicitud/respuesta por conexión, sin cabecera ni versión; el servidor hace un solo `recv(4096)`.

| `action` | Campos | Respuesta |
| --- | --- | --- |
| `run` | `command` (lista) | `job_id` |
| `list` | `status` opcional | `jobs` |
| `status` / `output` | `job_id` | `job` / `stdout`, `stderr` |
| `cancel` | `job_id` | `job_status=CANCELED` |
| `health` | — | conteos, listas, hasta 10 `FAILED` recientes |

Errores: `{"status":"error","operation","cause","suggestion"}`.

### TCP v1
- Cabecera de 4 bytes big-endian + JSON UTF-8; máx. 1 MiB por mensaje; profundidad JSON ≤ 16; varias solicitudes secuenciales por conexión.
- Sobre: `{"version":1,"request_id":"...","action":"..."}`; `request_id` (1–64 chars) solo correlaciona, no deduplica.
- Plazos fijos: 30 s inactividad, 5 s recepción, 5 s envío, 30 s espera de respuesta del cliente.
- Errores con `code` estable: `INVALID_LENGTH`, `INVALID_JSON`, `UNSUPPORTED_VERSION`, `INVALID_REQUEST`, `UNKNOWN_ACTION`, `JOB_NOT_FOUND`, `AMBIGUOUS_JOB_ID`, `INVALID_JOB_STATE`, `QUEUE_FULL`, `SERVICE_UNAVAILABLE`, `STORAGE_ERROR`, `RESPONSE_TOO_LARGE`, `INTERNAL_ERROR`.
- Respuestas > 1 MiB se rechazan sin truncar; no hay paginación.
- Un único núcleo (`JobManager`/`Scheduler`) para Unix y TCP; los cupos de conexión no alteran `max-running`. No es un clúster.

## 9. Seguridad

**Implementado (según limitaciones):** escucha solo en IP privada/loopback/link-local, lista `--allow-cidr`, cupos de conexión. **No hay TLS ni autenticación**: el tráfico va en claro y cualquier equipo de las redes permitidas puede operar el servicio.

**Propuesto, pendiente:** TCP desactivado por defecto, mTLS con huellas de certificado cliente, perfiles `local`/`lan`/`vpn`, cupos 32/4.

**Límites críticos:**
- Los trabajos corren con el **mismo UID** del daemon: pueden leer su base, logs y claves. No hay sandbox ni aislamiento entre operadores.
- Todos los operadores comparten todo el historial; UUID y `request_id` no son credenciales.
- Recomendado: cuenta dedicada sin root, directorios 0700, entorno sin secretos, no exponer a Internet ni a puertos públicos.
- En WSL2 el acceso LAN requiere red `mirrored` y firewall abierto en el puerto (8765 por defecto).

## 10. Duplicados

| Acción | Efecto al repetirla |
| --- | --- |
| `list`, `status`, `output` | Idempotentes (solo lectura) |
| `cancel` | La repetida devuelve error explícito; no altera el historial |
| `run` | **Crea un trabajo nuevo** con otro UUID |

Si se pierde la respuesta de `run` o `cancel`, **no reintentar**: consultar `list`/`status` primero. No hay deduplicación ni exactly-once.

## 11. Limitaciones clave

- Sin reejecución automática, reintentos, prioridades ni programación diferida.
- Sin streaming de salida; `output` puede estar vacío mientras corre.
- Sin migración de esquema; sin compartir base entre hosts o namespaces.
- IPC local: payloads > 4096 bytes o fragmentados pueden fallar.
- Prefijos de ID cortos pueden volverse ambiguos al crecer el historial.
- Sanitización de bitácoras heurística: puede no detectar todos los secretos.
- Plazos de v1 fijos, no configurables.

## 12. Solución de problemas

| Síntoma | Acción |
| --- | --- |
| `FileExistsError` al arrancar | Verificar que no hay otro daemon y retirar el `.sock` obsoleto a mano |
| `RecoveryBlocked` | Diagnosticar procesos; no borrar la base ni matar PIDs a ciegas |
| Error de lock en `--data-dir` | Otro daemon usa ese directorio |
| `AMBIGUOUS_JOB_ID` | Más caracteres del ID o `list --full-id` |
| `QUEUE_FULL` | Esperar o subir `--max-running` / `--queue-capacity` y reiniciar |
| Cliente no encuentra el daemon | Mismo valor en `--socket-path` y `JOBSY_SOCKET_PATH` |
| Slot ocupado tras cancelar | Esperar la recolección; revisar `jobsy health` |

**Nunca:** borrar `daemon.lock`, la base SQLite o sockets ajenos; matar procesos por PID; reintentar `run`/`cancel` a ciegas.