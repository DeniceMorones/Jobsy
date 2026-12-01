# Defectos y Limitaciones Conocidas (#131)

Este documento registra las restricciones operativas, limitaciones de diseño y defectos o comportamientos no soportados actualmente en **Jobsy**, derivados de la revisión de los módulos del daemon, CLI, persistencia, recuperación y transporte de red.

---

## Índice
1. [Limitaciones de Red y Transporte Remoto](#limitaciones-de-red-y-transporte-remoto)
2. [Limitaciones del Protocolo IPC y Sockets](#limitaciones-del-protocolo-ipc-y-sockets)
3. [Limitaciones de Ejecución, Cola y Cancelación](#limitaciones-de-ejecución-cola-y-cancelación)
4. [Limitaciones de Persistencia, Recuperación y Almacenamiento](#limitaciones-de-persistencia-recuperación-y-almacenamiento)
5. [Limitaciones de CLI, Identificadores y Bitácoras](#limitaciones-de-cli-identificadores-y-bitácoras)
6. [Defectos y Riesgos Operativos Observados](#defectos-y-riesgos-operativos-observados)

---

## Limitaciones de Red y Transporte Remoto

- **Sin cifrado ni autenticación en transporte TCP:** El transporte remoto TCP (`RemoteListener` en `src/daemon/remote_server.py`) transmite los mensajes en texto plano/JSON UTF-8 sin TLS/SSL ni autenticación criptográfica de clientes o servidor. El control de acceso se limita a la restricción de IP/red mediante `--allow-cidr`, a los límites de conexión (`--max-remote-connections` y `--max-connections-per-ip`) y a la exigencia de direcciones privadas, *loopback* o *link-local* (RNF-26).
- **Sin exposición a Internet ni interfaces comodín:** `--listen-host` exige una IP concreta privada, *loopback* o *link-local*, y rechaza `0.0.0.0`, `::`, nombres de host o direcciones públicas. `--allow-cidr` rechaza `/0` y redes no privadas.
- **Dependencia de configuración de red del sistema operativo y WSL2:** En entornos Windows + WSL2, la comunicación entre equipos en LAN requiere que el host tenga configurado el modo de red `mirrored` (o reglas de reenvío/firewall adecuadas) y que el perfil de red y el firewall de Windows permitan el puerto TCP configurado (por defecto `8765`).
- **Límites fijos de concurrencia remota:** Las conexiones remotas concurrentes están acotadas por `--max-remote-connections` (por defecto `8`, rango `1` a `64`) y `--max-connections-per-ip` (por defecto `2`, rango `1` a `64`). Si se excede el cupo, las nuevas conexiones son rechazadas con `SERVICE_UNAVAILABLE`.

---

## Limitaciones del Protocolo IPC y Sockets

- **Asimetría entre transporte local (`AF_UNIX`) y remoto (`AF_INET`/`AF_INET6` v1):**
  - El transporte TCP remoto utiliza el **Protocolo v1** con cabecera de longitud de 4 bytes en orden de red (`!I`), cuerpo JSON UTF-8 sin BOM, validación estricta de sobres (`version`, `request_id`, `action`), límites de tamaño/profundidad y plazos (*timeouts*).
  - El socket Unix local en `DaemonServer` (`src/daemon/server.py`) opera mediante lectura/envío directo de JSON UTF-8 en conexiones de corta duración (`conn.recv(4096)`), sin cabecera de longitud de 4 bytes ni validación de sobre v1.
- **Límite de tamaño de mensaje de 1 MiB (`MAX_MESSAGE_BYTES = 1_048_576`):** Tanto solicitudes como respuestas del protocolo v1 no pueden superar `1 MiB` (`1,048,576` bytes). Salidas voluminosas de `stdout`/`stderr` o listados extensos que superen ese tamaño al serializarse son rechazados (`RESPONSE_TOO_LARGE` / `INVALID_LENGTH`) y no se truncan automáticamente.
- **Restricciones estrictas del JSON en v1:** No se permiten claves duplicadas en objetos, constantes no estándar (`NaN`, `Infinity`, `-Infinity`), secuencias *lone surrogate* (`U+D800`–`U+DFFF`), BOM UTF-8 ni estructuras anidadas con más de `16` niveles (`MAX_JSON_DEPTH = 16`).
- **Tiempos de espera fijos en el protocolo v1:** Los plazos `IDLE_TIMEOUT` (`30.0 s`), `MESSAGE_TIMEOUT` (`5.0 s`), `SEND_TIMEOUT` (`5.0 s`) y `RESPONSE_TIMEOUT` (`30.0 s`) están definidos como constantes en `src/protocol/messages.py` y no son configurables por CLI o entorno.
- **Restricciones de ruta del socket Unix en Linux:** La ruta resuelta del socket no puede superar **107 bytes** (`MAX_SOCKET_PATH_BYTES`), debe ser absoluta (admitiendo `~`), sin caracteres NUL, con directorio padre existente y sin que el componente final sea un enlace simbólico (`islink`). El daemon no elimina un socket preexistente al iniciar ni borra al cerrar si el dispositivo/inodo no coincide con el socket propio.

---

## Limitaciones de Ejecución, Cola y Cancelación

- **Sin ejecución en shell ni expansión de comandos:** Los comandos se lanzan con `subprocess.Popen` (sin `shell=True`). No se interpretan tuberías (`|`), redirecciones (`>`, `<`), variables de entorno del shell ni comodines salvo que el usuario invoque explícitamente un intérprete como `bash -c ...`.
- **Capacidad acotada a procesos principales, no a árboles completos:** `--max-running` (por defecto `3`, $\ge 1$) y `--queue-capacity` (por defecto `100`, $\ge 0$) contabilizan reservas de trabajos principales del daemon, no todos los procesos descendientes que un trabajo pueda crear.
- **Liberación tardía de la reserva tras cancelar un trabajo activo:** Cuando se cancela un trabajo en ejecución (`RUNNING`), el estado pasa a `CANCELED` y se solicita terminación (`SIGTERM` y, tras `--cancel-grace` entre `> 0` y `60` segundos, `SIGKILL` al grupo de sesión si fue identificado), pero la reserva de concurrencia se libera únicamente cuando el proceso termina y es recolectado (`wait`/`communicate`).
- **Apagado del daemon con ventana acotada:** Al recibir `SIGINT` o `SIGTERM`, `JobManager.shutdown` concede hasta `5.0` segundos para la finalización de reservas activas antes de forzar cancelaciones sobre los procesos restantes. La duración total del apagado no está estrictamente acotada únicamente por `--cancel-grace`.
- **Sin reintentos ni programación diferida/priorizada:** La cola es FIFO acotada sin reejecución automática de trabajos fallidos ni prioridades o programación temporal.

---

## Limitaciones de Persistencia, Recuperación y Almacenamiento

- **Sin reejecución automática tras reinicio o caída:** `RecoveryService` (`src/daemon/recovery.py`) reconcilia el estado histórico sin volver a ejecutar comandos interrumpidos o cancelados durante el reinicio.
- **Bloqueo conservador (*Fail-Closed* / `RecoveryBlocked`) ante incertidumbre:** Si existen trabajos con `cleanup_pending`, en estado `RUNNING` o `QUEUED` con `launch_intent_at` cuya ausencia de proceso no pueda confirmarse de forma segura (por ejemplo, falta `boot_id`, falta identidad de proceso en el mismo arranque o el proceso sigue vivo), la recuperación se bloquea (`RecoveryBlocked`) y el servicio no ejecuta trabajo nuevo. No existe un comando para forzar el levantamiento manual del bloqueo; borrar archivos de datos o matar PIDs sin verificar está desaconsejado.
- **Dependencia de identidad de proceso y arranque en Linux (`/proc`):** La verificación de ausencia (`absence_confirmed` en `src/daemon/process_identity.py`) depende de `/proc/sys/kernel/random/boot_id` y `/proc/<pid>/stat` en Linux. No es portable a sistemas sin esa interfaz `/proc` ni debe compartirse el directorio de datos entre *namespaces* de procesos distintos.
- **No se garantiza salida parcial en RAM/pipes ni efectos externos *exactly-once*:** La persistencia en SQLite (`jobsy.sqlite3`, modo `DELETE` y `synchronous=EXTRA`) cubre los registros y resultados confirmados al finalizar, pero no garantiza la captura de bytes que estuvieran aún en buffers de memoria o *pipes* al momento de una caída abrupta ni la idempotencia de efectos externos del comando ejecutado.
- **Sin migración automática de esquema ni fusión entre bases:** Cambios incompatibles de esquema provocan `SchemaError` (no se reemplaza una base corrupta o incompatible por una vacía). Cambiar `--data-dir` selecciona otro directorio/base en lugar de migrar historial previo, y dos instancias del daemon no pueden compartir el mismo `--data-dir` (`fcntl.flock` exclusivo sobre `daemon.lock`).
- **Modo *Fail-Closed* ante fallos de almacenamiento:** Cualquier error de escritura o persistencia en repositorio bloquea nuevas ejecuciones (`is_accepting_jobs = False`, `stopping = True`) e intenta cancelar/limpiar trabajos activos.

---

## Limitaciones de CLI, Identificadores y Bitácoras

- **Ambigüedad potencial de IDs cortos:** Los identificadores cortos muestran los primeros `8` caracteres hexadecimales del UUID, y la resolución acepta prefijos de `8` a `32` caracteres hexadecimales sin guiones. A medida que crece el historial de trabajos, un prefijo puede volverse ambiguo (`AMBIGUOUS_JOB_ID`), obligando a usar más caracteres o el UUID completo (`jobsy list --full-id`).
- **Subcomandos `output` y `health` sin ejecutable corto propio:** A diferencia de `list`, `status`, `cancel` y `execute`, las operaciones `output` y `health` se invocan mediante `jobsy output` y `jobsy health`.
- **Posición de argumentos globales en `jobsy`:** `--host` y `--port` pertenecen al analizador principal de `jobsy` y deben pasarse antes del subcomando (o configurarse mediante `JOBSY_HOST` y `JOBSY_PORT`).
- **Sanitización heurística en bitácoras:** `src/daemon/logger.py` redacta patrones comunes de secretos (`password`, `token`, `api_key`, `authorization`, `Bearer`/`Basic`, etc.) y evita registrar argumentos completos de comandos o mensajes de excepciones no controladas (`describe_exception`). Sin embargo, al ser un filtro basado en expresiones regulares y palabras clave, no garantiza la detección de formatos de secretos arbitrarios o no etiquetados.
- **Límite de errores recientes en `health`:** `get_health_summary()` expone hasta los `10` trabajos en estado `FAILED` más recientes (ordenados por `finished_at` o `received_at`).

---

## Defectos y Riesgos Operativos Observados

- **Manejo de desconexión en el transporte local (`_handle_client` en `src/daemon/server.py`):** La lectura del socket Unix realiza una única llamada `conn.recv(4096)` por conexión antes de decodificar el JSON. Si el payload local excede `4096` bytes o llega fragmentado en múltiples `recv()`, el decodificador JSON podría fallar si el mensaje completo no entró en la primera lectura.
- **No se cierra `self.server_socket` explícitamente en `DaemonServer.stop()` antes de esperar hilos:** En `DaemonServer.stop()`, el bucle principal `while self.is_running:` depende de `self.server_socket.settimeout(0.2)` para comprobar `self.is_running` y salir tras `self.manager.shutdown(timeout=5.0)`. Si `self.manager.shutdown(...)` tarda cerca del límite o hay tráfico continuo en el socket Unix, el cierre del socket de escucha ocurre al final de `stop()`.
- **Posible colisión de nombres en comandos cortos del sistema:** Los ejecutables cortos instalados en el entorno virtual (`list`, `status`, `cancel`, `execute`) pueden colisionar con comandos del sistema o alias/funciones de shell (por ejemplo, `cancel` de impresión), requiriendo verificar `type -a` o usar `jobsy <subcomando>`.
- **Eliminación manual de sockets obsoletos:** Tras una caída abrupta o un cierre forzado donde no se haya limpiado el archivo `.sock`, el arranque del daemon se detiene (`FileExistsError`), requiriendo intervención manual para verificar que el proceso anterior no siga vivo y retirar el archivo de socket antes de reintentar.