# Jobsy

Jobsy es una herramienta para Linux que permite administrar la ejecución de tareas mediante una interfaz de línea de comandos (CLI) y un daemon. Ofrece ejecución concurrente, seguimiento de trabajos, consulta de resultados, cancelación, persistencia, recuperación conservadora y acceso remoto por red privada (TCP v1).

## Índice

1. [Propósito](#propósito)
2. [Funcionalidades implementadas](#funcionalidades-implementadas)
3. [Integrantes](#integrantes)
4. [Asignación de roles](#asignación-de-roles)
5. [Arquitectura](#arquitectura)
6. [Instalación](#instalación)
7. [Inicio rápido](#inicio-rápido)
8. [Identificadores de trabajos](#identificadores-de-trabajos)
9. [Advertencias importantes](#advertencias-importantes)
10. [Documentación importante](#documentación-importante)
11. [Estado del proyecto](#estado-del-proyecto)

## Propósito

Desarrollar una herramienta sencilla para:

- Ejecutar comandos y programas de forma concurrente.
- Consultar estados y resultados en tiempo real.
- Cancelar trabajos.
- Conservar el historial de ejecución y recuperarse de interrupciones.
- Administrar trabajos de forma remota sobre redes privadas autorizadas.

## Funcionalidades implementadas

- **Cola FIFO y concurrencia (Avance 2.1):** hasta 3 procesos principales simultáneos y 100 trabajos en espera por defecto. Límites configurables y rechazo de solicitudes cuando se agota la capacidad.
- **Persistencia y recuperación (Avance 2.2):** almacenamiento SQLite y recuperación conservadora, sin reejecución automática de trabajos.
- **Socket Unix configurable (Avance 2.5B):** selección del endpoint mediante `--socket-path` y `JOBSY_SOCKET_PATH`.
- **Transporte remoto TCP v1 (RF-18 / Avance 3.2):** escucha TCP opcional (`--listen-host`, `--listen-port`, `--allow-cidr`) con límites de conexiones y cliente CLI remoto (`--host`, `--port`, `JOBSY_HOST`, `JOBSY_PORT`) compartiendo la misma semántica del gestor.
- **Observabilidad:** consulta del estado del daemon mediante `jobsy health` y registro de eventos en bitácoras.
- **Administración de trabajos:** UUID persistente e IDs cortos en la CLI, con estados `QUEUED`, `RUNNING`, `SUCCEEDED`, `FAILED` y `CANCELED`.

## Integrantes

- **Gomez Rubio Alexia:** alexia.gomez5516@alumnos.udg.mx
- **Ibarra Bravo Jocelyn Naomi:** jocelyn.ibarra4401@alumnos.udg.mx
- **Lopez Fletes Benjamin:** benjamin.lopez4157@alumnos.udg.mx
- **Rico Morones Denice Estefania:** denice.rico4211@alumnos.udg.mx

## Asignación de roles

- **Arquitectura:** Benjamin Lopez Fletes.
- **Project Management & Backend:** Jocelyn Naomi Ibarra Bravo.
- **Backend Development:** Denice Estefania Rico Morones.
- **QA y Certificación:** Alexia Gomez Rubio.

## Arquitectura

El proyecto está organizado modularmente dentro de `src/`.

| Componente | Responsabilidad |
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

## Instalación

**Entorno de referencia:** Ubuntu 26.04.1 LTS sobre WSL2 con Python 3.14.4. Python >=3.10 es el mínimo declarado, pero no se verificó en esta tarea. No se certifican Linux nativo ni otras distribuciones.

Jobsy está escrito en Python y **no requiere compilación nativa**; se instala y empaqueta mediante `setuptools` dentro de un entorno virtual (`venv` y `pip`).

1. Clona el repositorio y entra al directorio del proyecto:

```bash
git clone <URL_del_repo> Jobsy
cd Jobsy
```

2. Crea y activa el entorno virtual, e instala el paquete:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
```

La instalación editable (`-e .`) refleja los cambios del código del clon y registra los comandos en `.venv/bin`. Para una instalación normal, utiliza `python -m pip install .`.

## Inicio rápido

Antes de iniciar el daemon, comprueba que no exista un servicio o socket previo. Si existe `/tmp/jobsy.sock`, **no inicies otro daemon ni elimines el socket**; consulta con su operador.

### Uso local

En una sesión de prueba autorizada sin daemon ni socket previo, ejecuta:

```bash
jobsy-daemon
```

En otra terminal, activa el mismo entorno virtual:

```bash
execute sleep 20
jobsy list
jobsy status ID_DEVUELTO
jobsy output ID_DEVUELTO
jobsy health
jobsy cancel ID_DEVUELTO
```

Sustituye `ID_DEVUELTO` por el ID corto del trabajo propio; también se acepta el UUID completo. Para detener tu daemon de prueba, utiliza `Ctrl+C` únicamente si estás autorizado y no atiende trabajos ajenos.

### Ejecución remota por red privada (TCP v1)

Consulta la [guía de usuario](docs/user-guide/README.md) para ver los pasos completos de red, WSL2 (`mirrored`) y firewall entre equipos.

Para habilitar el acceso remoto en el equipo servidor (usando una IP privada válida y una red permitida):

```bash
jobsy-daemon --data-dir /tmp/jobsy-demo --socket-path /tmp/jobsy-demo.sock \
  --listen-host 192.168.1.50 --allow-cidr 192.168.1.0/24
```
*(Reemplaza `192.168.1.50` y `192.168.1.0/24` con los valores necesarios)*

Desde un cliente en la red permitida (puerto por defecto `8765`), puedes usar `--host` o `JOBSY_HOST`:

```bash
jobsy --host 192.168.1.50 health
export JOBSY_HOST=192.168.1.50
export JOBSY_PORT=8765
jobsy list
```


La forma histórica `python3 -m src.daemon.server` también está disponible desde la raíz del repositorio. **No ejecutes ambas formas simultáneamente para la misma instancia.**

## Identificadores de trabajos

La CLI muestra IDs de ocho caracteres, por ejemplo `a1b2c3d4`. Se pueden usar en
`status a1b2c3d4`, `cancel a1b2c3d4` y `jobsy output a1b2c3d4` para un trabajo
propio. SQLite, IPC y bitácoras conservan el UUID completo.

Si un prefijo coincide con más de un trabajo, se rechaza sin actuar. Usa
`jobsy list --full-id` (también `list --full-id`) y copia el UUID completo o un
prefijo más largo sin guiones. Los scripts deben conservar UUID completos;
las pruebas que extraían UUID de la salida abreviada requieren adaptación de QA.
La búsqueda incluye el historial recuperado, sin migrar sus registros.
Para usar prefijos se necesita el daemon actualizado; coordina su reinicio con
el operador. Actualizar una instalación editable no recarga un daemon ya activo.

## Advertencias importantes

- Una solicitud aceptada no garantiza que el proceso termine correctamente; verifica su estado y resultados.
- La cancelación activa no libera la reserva hasta confirmar la finalización y recolección del proceso.
- La recuperación no reejecuta automáticamente trabajos y puede bloquear el arranque ante procesos supervivientes o situaciones inciertas.
- **No mates procesos solo por su PID registrado ni borres SQLite, journals, `daemon.lock` o sockets para eludir bloqueos de recuperación.**
- Cambiar `--data-dir` selecciona otra base de datos; no migra el historial ni resuelve de forma segura un bloqueo previo.
- El acceso remoto está deshabilitado por defecto y solo admite direcciones IP privadas o de loopback (`--listen-host`) junto con redes privadas explícitas (`--allow-cidr`); nunca exponga el servicio directamente a Internet ni use `0.0.0.0`.
- Los comandos cortos `list`, `status` y `cancel` pueden colisionar con herramientas del sistema. Usa `jobsy list`, `jobsy status` y `jobsy cancel` si existe una ambigüedad.

Consulta la [guía de usuario](docs/user-guide/README.md) antes de realizar operaciones de configuración, recuperación o diagnóstico.


## Documentación importante

- [Guía de usuario](docs/user-guide/README.md): instalación, comandos, configuración remota, protocolo y solución de problemas.
- [Guía Técnica](docs/technical-guide/Guia_Tecnica.md): Guía técnica de Jobsy
- [Defectos y Limitaciones](docs/technical-guide/Defectos_Limitaciones.md): Documento que describe los defectos y limitaciones actuales del sistema.
- [Contratos públicos](docs/technical-guide/interfaces-publicas.md): interfaces del sistema.
- [Protocolo de red v1](docs/technical-guide/protocolo-red-v1.md) y [ADR-008](docs/technical-guide/ADR-008-Protocolo-de-Red-Versionado.md): contrato de protocolo de red v1.
- [ADR-004: Cola y límite de concurrencia](docs/technical-guide/ADR-004-Cola-y-Limite-de-Concurrencia.md).
- [ADR-006: Recuperación](docs/technical-guide/ADR-006-Recuperacion.md).
- [ADR-007: Cancelación](docs/technical-guide/ADR-007-Cancelacion.md).


## Estado del proyecto

Jobsy incorpora ejecución concurrente, cola acotada, persistencia SQLite, recuperación conservadora, socket Unix configurable y transporte remoto TCP v1 para redes privadas.


