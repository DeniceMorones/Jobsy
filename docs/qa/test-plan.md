# Plan de pruebas — Jobsy (Avance 1 a Avance 3 / Entrega Final)

## 1. Objetivo

Verificar que Jobsy cumpla de forma integral, reproducible y segura con los requisitos funcionales y no funcionales desde la administración local (Avance 1) y la evolución de ciclo de vida, observabilidad, persistencia y estrés (Avance 2 / Technical Review 2) hasta la operación remota mediante protocolo TCP versionado y control de acceso en LAN/VPN (Avance 3 / PR #135).

## 2. Alcance

### 2.1 Administración local y ciclo de vida de trabajos (Avances 1 y 2)
- Validación de comandos, argumentos, IDs cortos (8 caracteres) y compatibilidad con UUID completos o prefijos válidos (`TC-001` a `TC-006`, `TC-150` a `TC-164`).
- Ejecución no bloqueante de procesos, captura separada de `stdout` y `stderr` (incluyendo salidas mayores a 4096 bytes), códigos de salida y marcas de tiempo (`TC-007` a `TC-014`, `TC-071` a `TC-075`).
- Consulta, listado, filtrado por estado, cancelación (`QUEUED`, `RUNNING`, cancelación repetida, período de gracia `--cancel-grace` y escalamiento de `SIGTERM` a `SIGKILL`) y gestión de grupos/sesiones de procesos (`TC-015` a `TC-022`, `TC-076` a `TC-087`).
- Inicio y apagado controlado del servicio, rechazo de nuevas peticiones tras `shutdown`, eliminación de socket UNIX, configuración de socket personalizado (`--socket-path`, `JOBSY_SOCKET_PATH`, expansión `~`, límites de ruta) y aislamiento de fallos de `cleanup` (`TC-023` a `TC-070`, `TC-088` a `TC-090`).
- Idempotencia/semántica de solicitudes duplicadas, resumen de salud (`health`), errores estructurados con sugerencias operativas, bitácora centralizada (`jobsy.log`), correlación mediante `ReqID` y observabilidad de cola/desconexiones (`TC-091` a `TC-126`).
- Recuperación tras reinicio/interrupción (sin reejecución automática), estrés de carga y liberación de recursos (procesos hijos, FDs, RSS y socket), instalación limpia sin `root`/sin *warnings* y batería consolidada ejecutable mediante un único comando (`TC-127` a `TC-149`).

### 2.2 Operación remota y red LAN/VPN (Avance 3 — PR #135)
- Protocolo de red versionado con cabecera de 4 bytes big-endian y JSON UTF-8: delimitación, tolerancia a fragmentación byte a byte, tramas agrupadas, lecturas/escrituras parciales, validación de longitudes (`1` a `1048576` bytes), *timeouts* de lectura/inactividad, rechazo de codificación/JSON inválido o profundidad excesiva, validación de versión y `request_id`, y límite de respuesta a 1 MiB (`TC-165` a `TC-180`).
- Configuración de servidor remoto deshabilitada por defecto, escucha restringida a IP privada/loopback (sin comodines `0.0.0.0`/`::`, *hostnames* ni IPs públicas), *allowlist* obligatoria de redes/IPs privadas al habilitar TCP, validación de puertos y límites de conexión (`TC-181` a `TC-195`).
- Paridad de operaciones remotas y locales (`health`, `run`, `list`, `status`, `output`, `cancel`), estado compartido entre transportes UNIX y TCP, variables `JOBSY_HOST` y `JOBSY_PORT` y prevalencia de opciones explícitas (`TC-196` a `TC-214`).
- Seguridad y sanitización de registros: no registrar argumentos de trabajos, redacción de secretos (`clave=valor`, `--api-key`, `Authorization: Bearer`), permisos `0600` en `jobsy.log`, auditoría de conexiones aceptadas/rechazadas por *allowlist* y sanitización de errores internos (`TC-215` a `TC-228`).
- Concurrencia de red, límites de conexión por IP y global, aislamiento ante clientes lentos/JSON inválido/desconexiones abruptas, coexistencia UNIX/TCP y apagado con clientes activos (`TC-229` a `TC-239`).
- Rendimiento en *loopback* con 100 trabajos (`status <= 1000 ms`, `list` y `health`) y pruebas de integración en LAN entre dos equipos (`TC-240` a `TC-260`).
- Pruebas complementarias de seguridad extendida (`TC-261` a `TC-267`, registradas fuera de los 260 casos del catálogo original).

## 3. Fuera de alcance

- Exposición directa del servicio a Internet o escucha en interfaces públicas (prohibido por diseño y política del proyecto).
- Autenticación/cifrado de transporte avanzado más allá de los controles de red LAN/VPN, *allowlist*, límites de conexión y redacción de secretos contemplados en el alcance actual.
- Pruebas de rendimiento *multi-client* de 100 trabajos concurrentes simultáneos o mediciones de latencia LAN equivalentes al escenario *loopback* de 100 trabajos (documentadas como complementarias).

## 4. Componentes bajo prueba

- Validación de comandos e identificadores (IDs cortos y UUID).
- Modelo de trabajo (`Job`), administrador (`JobManager`), planificador/cola y persistencia/recuperación.
- Ejecutor de procesos, grupos/sesiones de procesos, captura de `stdout`/`stderr` y mecanismos de cancelación/limpieza.
- Daemon del servicio (`DaemonServer`), *endpoints* UNIX y TCP, protocolo de red v1 y gestor de configuración/seguridad.
- Clientes CLI (`jobsy`, `jobsy-daemon`, `execute`, `list`, `status`, `cancel`) y variables de entorno (`JOBSY_SOCKET_PATH`, `JOBSY_HOST`, `JOBSY_PORT`).
- Sistema de bitácora (`jobsy.log`), correlación por `ReqID` y *suite* automatizada de QA (`test/run_qa_suite.py`).

## 5. Tipos de prueba

- Pruebas funcionales y de paridad local/remota.
- Pruebas negativas, de validación de entradas y de errores estructurados.
- Pruebas de integración (IPC UNIX, TCP *loopback* y operación entre dos equipos en LAN).
- Pruebas de robustez, concurrencia, desconexiones, recuperación tras reinicio y aislamiento de fallos.
- Pruebas de seguridad (control de acceso por *allowlist*, escucha por defecto deshabilitada, permisos `0600` y redacción de secretos en *logs*/respuestas).
- Pruebas de rendimiento/estrés y de reproducibilidad/instalación limpia.
- Pruebas de regresión mediante batería consolidada.

## 6. Ambiente

Las pruebas se han ejecutado sobre entornos Linux en las siguientes configuraciones documentadas:

- **WSL2 (x86_64):** Windows 11 como *host*, Ubuntu 26.04.1 LTS (kernel `6.18.33.2-microsoft-standard-WSL2`, modo *mirrored* en PR #135), Python `3.14.4`, Git `2.53.0` y entorno virtual `.venv`.
- **VM Linux ARM64 (`aarch64`):** Ubuntu Server 26.04.1 LTS (kernel `7.0.0-38-generic` en PR #110; UTM sobre Apple Silicon en PR #135), Python `3.14.4`, Git `2.53.0` y `.venv`.
- **Entorno LAN de dos equipos (PR #135):** PC A (`192.168.100.64`, TCP `8765`) y PC B (`192.168.100.151`, Ubuntu Server 26.04.1 ARM64), sin credenciales reales.

## 7. Criterios de entrada

- Código y *commits* integrados en la rama bajo prueba con *working tree* limpio y dependencias instaladas en un entorno virtual (`.venv`) sin privilegios `root`/`sudo`.
- Instrucciones claras de instalación, configuración de *socket*/TCP/*allowlist* y ejecución de pruebas.
- Entorno de red preparado (interfaz *loopback* y, para pruebas LAN, conectividad privada entre equipos en el puerto configurado sin exposición a Internet).

## 8. Criterios de salida

- Cobertura documentada de los casos aplicables del alcance (`TC-001` a `TC-260`, más escenarios complementarios registrados).
- Ejecución de la batería consolidada (`python test/run_qa_suite.py`) y pruebas de integración/regresión correspondientes con resultados `PASS`/`FAIL` y evidencias asociadas.
- Defectos e incidentes documentados y revalidados (`INC-001` a `INC-005` y observaciones `OBS-*`), con condiciones o hallazgos pendientes explícitamente asentados.
- Evidencias de ejecución almacenadas y referenciadas en el repositorio.

## 9. Riesgos y limitaciones

- **Hallazgo de seguridad complementario (`TC-263` / `EV-038`):** en pruebas de seguridad extendida fuera del catálogo original de 260 casos se detectó sanitización incompleta de `Digest` con datos ficticios, excluida de la batería de cierre por falta de tiempo y pendiente de corrección; no se ha emitido aprobación integral de seguridad.
- **Alcance de mediciones de rendimiento (`RNF-05`):** la validación de 100 trabajos y latencia `<= 1000 ms` se verificó en *loopback* sobre trabajos completados/consultas secuenciales, y la medición LAN se realizó sobre conexión TCP persistente con 4 trabajos sin incluir *handshake* TCP ni arranque de CLI.
- **Observaciones operativas menores:** persisten observaciones no bloqueantes documentadas durante las ejecuciones (p. ej., mensaje de salida en cancelación con `exit_code=-15`, detalle del mensaje en respuesta incompleta o duplicidad de mensaje al detener el servicio).

## 10. Evidencias

Las evidencias de ejecución se almacenan en `docs/qa/evidence/` (incluyendo `evidence/avance-3/` para las revalidaciones y regresiones del Avance 3) y se catalogan en `test-cases.md` como `EV-001` a `EV-040` (junto con bitácoras/reproducciones asociadas como `EV-030-INC-002-reproduction.txt`, `EV-034-remote-lan-daemon.txt`, `EV-036-INC-002-revalidation.txt` y `EV-037-INC-005-revalidation.txt`).