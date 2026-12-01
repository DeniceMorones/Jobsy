# Guía de Usuario de Jobsy

---

## Índice
1. [Instalación en Linux o WSL](#instalación-en-linux-o-wsl)
2. [Arranque y Verificación Manual](#arranque-y-verificación-manual)
3. [Argumentos y Comandos](#argumentos-y-comandos)
4. [Cola y Concurrencia: Avance 2.1](#cola-y-concurrencia-avance-21)
5. [Persistencia y Recuperación: Avance 2.2](#persistencia-y-recuperación-avance-22)
6. [Socket Unix Configurable: Avance 2.5B](#socket-unix-configurable-avance-25b)
7. [Cliente Remoto y Configuración de Red (TCP v1)](#cliente-remoto-y-configuración-de-red-tcp-v1)
8. [Especificación del Protocolo IPC y Sockets](#especificación-del-protocolo-ipc-y-sockets)
9. [Observabilidad y Bitácoras](#observabilidad-y-bitácoras)
10. [Resolución de Problemas](#resolución-de-problemas)
11. [Pruebas Seguras de los Adaptadores](#pruebas-seguras-de-los-adaptadores)

---

## Instalación en Linux o WSL

> **Referencia de desarrollo:** Ubuntu 26.04.1 LTS sobre WSL2 con Python 3.14.4.
> Python >=3.10 es el mínimo declarado, no una versión verificada en esta tarea. No se certifican Linux nativo ni otras distribuciones.

Se necesitan `venv` y `pip`. Dentro del clon ejecute:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
```

### Detalles de instalación
- `-e .` instala en modo editable: los cambios de código del clon se reflejan sin reinstalar. Si cambian los metadatos o puntos de entrada, repite la instalación.
- Para instalar una copia normal usa `python -m pip install .` en su lugar.
- El backend de construcción es `setuptools`; `pip` puede descargarlo durante la instalación. 
- Jobsy no declara dependencias externas de ejecución.

### Uso del entorno virtual
Activa el mismo entorno en cada nueva terminal mediante:
```bash
source /ruta/a/Jobsy/.venv/bin/activate
```
*(Sustituye la ruta por tu clon)*

Los ejecutables quedan dentro de `.venv/bin`, disponibles al activar ese entorno; no se instalan automáticamente como comandos globales. Tras instalar, puedes cambiar de directorio y seguir usando los comandos. Usa `deactivate` para salir.

---

## Arranque y Verificación Manual

### Comprobación de Socket previo
Para el endpoint predeterminado, comprueba si ya existe `/tmp/jobsy.sock`:
```bash
test -e /tmp/jobsy.sock || test -L /tmp/jobsy.sock
```
Para uno personalizado, comprueba la ruta elegida en su lugar.

> **Importante:** Si existe, no arranques otro daemon ni borres el socket de un servicio activo: confirma con su operador si puedes reutilizarlo. El arranque rechaza una ruta de socket existente. Un socket sobrante de una caída requiere diagnóstico manual de su propietario (en entornos de prueba aislados, asegúrate de que el proceso terminó antes de ejecutar `rm /tmp/ruta-del-socket.sock`).

### Inicio e interacción básica
En una sesión de prueba autorizada sin daemon ni socket previo, inicia el daemon:

```bash
jobsy-daemon
```
*El servicio permanece en primer plano.*

En otra terminal, activa el entorno y usa:

```bash
execute sleep 20
jobsy list
jobsy list --status RUNNING
jobsy status ID_DEVUELTO
jobsy output ID_DEVUELTO
jobsy health
jobsy cancel ID_DEVUELTO
```

> Reemplaza `ID_DEVUELTO` por el ID corto que devuelve `execute`; el UUID completo también funciona. Consulta y cancela únicamente el trabajo que acabas de crear.

### Alternativas de arranque
Puedes comparar con la CLI original:
```bash
python3 -m src.client.cli run -- sleep 20
```

El arranque original `python3 -m src.daemon.server` también se conserva; es una alternativa a `jobsy-daemon`, no un segundo servicio para arrancar simultáneamente.

Para detener exclusivamente tu daemon de prueba, usa `Ctrl+C` en su terminal. Este procedimiento crea trabajos y cambia el estado del servicio; es manual.

---

## Argumentos y Comandos

Además de `execute`, `jobsy` y `jobsy-daemon`, la instalación ofrece los siguientes comandos cortos en el entorno virtual activado:

| Comando corto | Equivalencia |
| --- | --- |
| `list` | `jobsy list` |
| `list --status RUNNING` | `jobsy list --status RUNNING` |
| `status ID_DEVUELTO` | `jobsy status ID_DEVUELTO` |
| `cancel ID_DEVUELTO` | `jobsy cancel ID_DEVUELTO` |

> **Advertencia de colisión:** Estos comandos pueden coincidir con herramientas del sistema, especialmente `cancel` de servicios de impresión. Comprueba `type -a list status cancel`: `.venv/bin` se antepone al `PATH` al activar el entorno, pero los alias y funciones de shell pueden prevalecer. Usa las formas `jobsy ...` si existe una colisión. No elimines comandos del sistema. Reinstala con `python -m pip install -e .` para incorporar los nuevos ejecutables.

Los seis ejecutables son `execute`, `jobsy`, `jobsy-daemon`, `list`, `status` y `cancel`.
Las operaciones `output` y `health` se utilizan como `jobsy output` y `jobsy health`; no están registradas como ejecutables independientes.

### Opciones globales de transporte en la CLI (`jobsy`)
Las opciones de conexión remota deben colocarse **antes** del subcomando:
- `--host IP`: Dirección IP del daemon remoto en la red privada (alternativa a la variable de entorno `JOBSY_HOST`). Si se omite y `JOBSY_HOST` no está definida, la CLI utiliza el socket Unix local.
- `--port PUERTO`: Puerto TCP del daemon remoto (predeterminado: `8765`, o la variable de entorno `JOBSY_PORT`). Debe ser un entero entre `1` y `65535`. *Nota: `JOBSY_PORT` solo se evalúa cuando el modo remoto está activo.*

Ejemplo de invocación con opciones globales:
```bash
jobsy --host 192.168.1.50 --port 8765 list --status RUNNING
```

### Detalles de comandos
- `list --help`, `status --help` y `cancel --help` muestran la ayuda de sus subcomandos. `status` y `cancel` requieren un ID; `list` no requiere argumentos.
- `jobsy output ID_DEVUELTO`: Muestra el `stdout` (en salida estándar) y `stderr` (en error estándar) del proceso.
- `jobsy health`: Despliega un resumen en tiempo real del estado de salud del daemon, indicando si el servicio está activo, si existen errores de almacenamiento y detallando los trabajos en ejecución (`RUNNING`), en cola (`QUEUED`) y los errores recientes (`FAILED`, hasta los últimos 10).

### IDs cortos

`execute`, `list`, `status`, `cancel` y `jobsy health` muestran ocho caracteres del UUID.
`status`, `cancel` y `jobsy output` admiten el UUID completo o un prefijo único de 8 a 32 caracteres hexadecimales sin guiones, sin distinguir mayúsculas.

```bash
jobsy list
jobsy list --full-id
list --status RUNNING --full-id
```

Conserva el ID del trabajo propio al enviarlo. Si aparece un error de ambigüedad, consulta el listado completo y utiliza el UUID o un prefijo más largo. La resolución incluye trabajos terminales y recuperados, incluso si filtras `list`. No se ejecuta una cancelación cuando hay varios candidatos. Un prefijo puede volverse ambiguo al crear otros trabajos; los scripts deben guardar UUID completos. La base, las respuestas IPC y las bitácoras conservan la identidad original. La opción `--full-id` solo afecta al listado; no se pasa como opción de `execute`.


### Uso de `execute`
`execute` envía sus argumentos a la operación `run`, conservando sus límites:

```bash
execute ls -l /tmp
execute printf '%s\n' 'texto con espacios' '--literal'
execute '/ruta/con espacios/programa' --opcion 'valor con espacios'
jobsy run -- ls -l /tmp
```

- Escribe `execute sleep 20`, sin encerrar todo el comando en una sola cadena. `execute 'sleep 20'` intentaría ejecutar un programa cuyo nombre contiene un espacio.
- La forma histórica `jobsy run 'sleep 20'` conserva su interpretación anterior.
- `execute` no añade una shell, ni interpreta tuberías o redirecciones. Las comillas las procesa tu shell antes de invocarlo. 
- Usa `jobsy --help` para la ayuda; las opciones que siguen al programa en `execute` pertenecen al programa ejecutado.

### Códigos de salida CLI
Los códigos de salida de la CLI se mantienen en modo local y remoto:
- `0`: Solicitud correcta.
- `1`: Error (de ejecución, red, protocolo, cola llena o estado inválido).
- `2`: Sintaxis incorrecta o parámetros inválidos.

*Un envío exitoso no garantiza que el trabajo termine correctamente; consulta `jobsy status ID_DEVUELTO`.*

---

## Cola y Concurrencia: Avance 2.1

En un entorno autorizado sin daemon ni socket previo:

```bash
jobsy-daemon --max-running 3 --queue-capacity 100
# Alternativa heredada; no ejecutar un segundo daemon:
python3 -m src.daemon.server --max-running 3 --queue-capacity 100
```

### Parámetros y reglas de la cola
- Los valores predeterminados son **3** (`max-running`) y **100** (`queue-capacity`).
- `max-running` debe ser un entero $\ge 1$; `queue-capacity`, un entero $\ge 0$.
- Los argumentos inválidos terminan con código `2` antes de abrir el socket.
- Los límites se fijan al iniciar; no cambian en caliente.
- La capacidad de cola cuenta solo trabajos esperando una reserva. Con capacidad `0` se aceptan trabajos únicamente cuando hay una reserva libre.
- Al completarse, fallar o recolectarse un proceso cancelado se despacha automáticamente el primer trabajo pendiente.
- Si se llenan procesos y espera, `execute`/`jobsy run` reciben un error de cola llena (salida CLI `1`), sin un trabajo residual.
- El límite abarca procesos principales por daemon, no árboles de descendientes.

### Ejemplo de observación
1. Inicia tu daemon de prueba con `--max-running 1 --queue-capacity 1`.
2. Envía tres veces `execute sleep 30` desde otra terminal:
   - El **primero** ocupa una reserva.
   - El **segundo** espera en cola.
   - El **tercero** se rechaza mientras sigan ocupados.
3. Consulta `jobsy list` y cancela solo los IDs propios.
   - Un cancelado en espera no arranca.
   - Una cancelación activa se confirma inmediatamente, pero el slot queda ocupado hasta terminar y recolectar el proceso; `finished_at` puede aparecer como `-`.

### Gracia de cancelación

`jobsy-daemon --cancel-grace 2` configura la espera entre SIGTERM y SIGKILL;
se admite un número mayor que 0 y hasta 60 segundos. Executor señala el grupo
propio del trabajo cuando lo ha identificado, incluyendo descendientes que
permanezcan en él. Este plazo no limita la duración total del apagado.

### Cierre del Daemon (Ctrl+C)
`Ctrl+C` en tu daemon cierra admisión, cancela la espera, concede hasta cinco segundos a los activos y cancela los restantes. No uses esta prueba con trabajos ajenos. No borres sockets como parte de pruebas automáticas.

### Comprobaciones del Scheduler y procesos
Desde la raíz del clon:

```bash
python -B -m unittest discover -s test -p 'test_scheduler.py' -v
python -B -m unittest discover -s test -p 'test_queue_processes.py' -v
```

> **Nota:** La primera suite usa procesos simulados. La segunda crea hijos propios, sin iniciar un daemon. No ejecutar `test_queue_ipc.py` ni descubrimiento global hasta que QA adapte la prueba IPC a un directorio de datos y un socket temporales: la versión actual no especifica directorio de datos. La adaptación de desarrollo se conserva únicamente en la copia local excluida.

---

## Persistencia y Recuperación: Avance 2.2

El daemon guarda `jobsy.sqlite3` en `--data-dir`. El predeterminado es `$XDG_STATE_HOME/jobsy` cuando `$XDG_STATE_HOME` es absoluto; de lo contrario, `~/.local/state/jobsy`. Usa un directorio privado en el sistema Linux local, fuera del clon. No compartas la base entre namespaces de procesos distintos.

En una sesión autorizada sin otro daemon ni socket existente:

```bash
jobsy-daemon --data-dir "$HOME/.local/state/jobsy-prueba" --max-running 3 --queue-capacity 100
# Alternativa, no iniciar simultáneamente:
python3 -m src.daemon.server --data-dir "$HOME/.local/state/jobsy-prueba"
```

### Configuración y límites
- `--data-dir` no cambia `/tmp/jobsy.sock`. Dos instancias no pueden compartir ni el socket ni el directorio de datos.
- El daemon acepta `--socket-path`; los clientes locales seleccionan esa misma ruta mediante `JOBSY_SOCKET_PATH`.
- Cambiar `--data-dir` selecciona otra base, no migra el historial existente.
- Véanse los [contratos públicos](../technical-guide/interfaces-publicas.md) y [ADR-007](../technical-guide/ADR-007-Cancelacion.md).

### Verificación de reinicio limpio
1. Envía `execute printf 'persistente'`, conserva el ID y espera a que `jobsy status ID_DEVUELTO` indique `SUCCEEDED`.
2. Detén solo tu daemon con `Ctrl+C` y vuelve a iniciarlo con el mismo `--data-dir`.
3. `jobsy list` y `jobsy status ID_DEVUELTO` deben conservar el historial.
4. `stdout`/`stderr` se guardan en SQLite y se pueden consultar en cualquier momento desde la terminal ejecutando `jobsy output ID_DEVUELTO`.

### Reglas de recuperación
- No hay reejecución automática.
- Los trabajos anteriores `QUEUED` sin intención de lanzamiento se recuperan como `CANCELED`; los terminales verificados se conservan.
- Una ejecución interrumpida se marca `FAILED` con código desconocido solo cuando se confirma que el proceso principal ya no ejecuta. Sus timestamps conocidos se preservan; `finished_at` puede ser `-`.
- El daemon informa IDs y motivos de recuperación en su terminal.

### Bloqueos de seguridad
- Si hay un proceso superviviente o una intención sin identidad confirmada, el arranque se bloquea.
- **No mates un PID** solo por aparecer en la base.
- **No borres SQLite, journals, `daemon.lock` ni sockets** para saltarte la comprobación.
- Una intención sin PID puede seguir siendo incierta tras terminar el proceso: no hay override automático en el mismo arranque Linux.
- Consulta **ADR-006** antes de cualquier intervención; un nuevo arranque Linux permite descartar procesos del arranque anterior solo si su `boot_id` está registrado.
- No existe un comando para levantar manualmente el bloqueo; si falta esa identidad, permanece.
- No reinicies un entorno compartido sin autorización.

### Manejo de errores de escritura
Ante un error de escritura (*Fail-Closed*), se bloquean nuevas ejecuciones, se informa del fallo y se intenta limpiar los procesos propios. La sesión no se marca limpia. Resuelve el problema de almacenamiento antes de reiniciar. Una base corrupta o incompatible no se reemplaza por una vacía.

### Alcance de la garantía
La garantía cubre metadatos y resultados confirmados en SQLite. No garantiza salida parcial que estaba en RAM/pipes ni efectos externos exactamente una vez. No cambies el directorio para esquivar un bloqueo por procesos supervivientes.

---

## Socket Unix Configurable: Avance 2.5B

El valor predeterminado es `/tmp/jobsy.sock`. Para una instancia propia aislada, prepara un directorio privado y existente, por ejemplo:
```bash
mkdir -p -m 700 "$HOME/.local/state/jobsy-local"
```
Comprueba que no contenga un socket de otra instancia; no lo elimines.

### Inicialización del daemon con Socket personalizado
```bash
jobsy-daemon --socket-path "$HOME/.local/state/jobsy-local/control.sock" --data-dir "$HOME/.local/state/jobsy-local"
# Alternativa heredada, no ejecutar simultáneamente:
python3 -m src.daemon.server --socket-path "$HOME/.local/state/jobsy-local/control.sock" --data-dir "$HOME/.local/state/jobsy-local"
```

### Configuración del cliente
En otra terminal, activa el entorno y selecciona el mismo endpoint:

```bash
export JOBSY_SOCKET_PATH="$HOME/.local/state/jobsy-local/control.sock"
execute sleep 20
jobsy list
list --status RUNNING
status ID_DEVUELTO
cancel ID_DEVUELTO
```

*(Sustituye `ID_DEVUELTO` por el ID corto único o el UUID completo de tu trabajo)*

- La variable `JOBSY_SOCKET_PATH` se lee en cada solicitud y afecta también a los subcomandos `jobsy` y al módulo heredado del cliente.
- El daemon solo usa `--socket-path` o el predeterminado, no la variable.
- `unset JOBSY_SOCKET_PATH` restaura el endpoint predeterminado del cliente.
- Para una instalación no editable, reinstala el paquete tras actualizarlo.

### Validaciones y restricciones de la ruta
- Se exige ruta absoluta (se permite `~`), sin NUL, con nombre de archivo y padre existente.
- El padre se resuelve, pero no el componente final: se rechazan enlaces simbólicos finales.
- El límite Linux es de **107 bytes** de ruta resuelta, no caracteres.
- Una variable vacía es un error, no una solicitud de usar el predeterminado.
- El daemon devuelve `2` ante configuración inválida; el cliente devuelve `1` ante endpoint inválido o fallo de conexión.
- Los permisos se aplican por el sistema; Jobsy no crea ni cambia permisos del padre del socket. Usa un directorio privado de confianza: no se promete protección contra un usuario que pueda sustituirlo.

### Comportamiento del Socket
- El arranque rechaza cualquier ruta final existente, incluso un socket obsoleto. No la borra ni la sobrescribe.
- El cierre solo elimina su propia ruta si coincide su identidad de dispositivo/inode, sin seguir enlaces finales.
- Cambiar de socket no permite compartir un directorio de datos entre daemons: se conserva `flock`.

---

## Cliente Remoto y Configuración de Red (TCP v1)

Jobsy incorpora un transporte TCP remoto opcional que comparte el mismo gestor de trabajos (`JobManager`) que el socket Unix local. Por seguridad, **el acceso remoto está apagado por defecto**; si se omite `--listen-host`, el daemon no abre ningún puerto de red.

### Parámetros de red del Daemon (`jobsy-daemon`)

| Parámetro | Predeterminado | Descripción y reglas de validación |
| --- | --- | --- |
| `--listen-host IP` | `None` (apagado) | Dirección IP privada, de enlace local (`link-local`) o *loopback* donde escuchará el daemon. **Se rechazan** nombres de dominio, `0.0.0.0`, `::` o direcciones públicas. |
| `--listen-port PUERTO` | `8765` | Puerto TCP de escucha (`1` a `65535`). |
| `--allow-cidr CIDR` | `[]` | Subred privada autorizada (ej. `192.168.1.0/24` o `127.0.0.0/8`). **Obligatorio** si se usa `--listen-host`; es repetible para permitir múltiples subredes. Se rechaza `/0` o rangos públicos. |
| `--max-remote-connections N` | `8` | Límite global de conexiones TCP concurrentes (`1` a `64`). |
| `--max-connections-per-ip N` | `2` | Límite de conexiones TCP simultáneas por cada dirección IP cliente (`1` a `64`). |

#### Ejemplo de prueba local en loopback (`127.0.0.1`)
Si hay un socket previo huérfano de una prueba anterior, verifica que no haya procesos activos y límpialo antes de iniciar:
```bash
rm -f /tmp/jobsy-prueba.sock
jobsy-daemon --socket-path /tmp/jobsy-prueba.sock --data-dir /tmp/jobsy-prueba-data \
  --listen-host 127.0.0.1 --allow-cidr 127.0.0.0/8 --queue-capacity 100
```

---

### Guía paso a paso: Ejecución remota en red local (PC A y PC B)

> **Requisito previo:** Ambos equipos (**PC A** como servidor/daemon y **PC B** como cliente remoto) deben estar conectados a la misma red local (LAN/Wi-Fi privada, no red de invitados). Si existe un socket viejo de pruebas anteriores en PC A, elimínalo antes de arrancar.

#### Paso 1: Configurar red en modo *Mirrored* en Windows (PC A con WSL2)
Para que WSL2 exponga directamente la interfaz de red física de Windows hacia la LAN sin NAT oculto:
1. Abre el Bloc de notas en Windows y crea el archivo `C:\Users\<TU_USUARIO>\.wslconfig` (asegúrate de que inicie con punto y **no** termine en `.txt`) con el siguiente contenido:
   ```ini
   [wsl2]
   networkingMode=mirrored
   ```
2. Abre **PowerShell** y reinicia WSL para aplicar el cambio *(Nota: esto detendrá cualquier daemon que estuviera corriendo en WSL)*:
   ```powershell
   wsl --shutdown
   ```
3. Abre nuevamente tu terminal de WSL y verifica tu dirección IP en la LAN:
   ```bash
   hostname -I
   ```
   Debe mostrarte la IP asignada por tu router (por ejemplo, `192.168.1.50` o `192.168.100.15`), y **no** una IP interna `172.x.x.x`. Anota esta IP y su subred correspondiente (ej. si tu IP es `192.168.1.50`, tu red es `192.168.1.0/24`).
   > *Nota:* Si usas DHCP (IP dinámica), tu IP puede cambiar al reiniciar el equipo; verifica siempre con `hostname -I` antes de levantar el daemon.

#### Paso 2: Habilitar el puerto en el Firewall de Windows (PC A)
Windows bloquea por defecto las conexiones entrantes. Abre **PowerShell como Administrador** y ejecuta:

```powershell
# Verifica que el perfil de red esté en Private (si dice Public, cámbialo):
Get-NetConnectionProfile
# Set-NetConnectionProfile -NetworkCategory Private

# Crea la regla de entrada solo para el puerto 8765 y solo para tu subred local:
New-NetFirewallRule -DisplayName "Jobsy demo" -Direction Inbound -Protocol TCP `
  -LocalPort 8765 -RemoteAddress 192.168.1.0/24 -Profile Private -Action Allow
```
*(Sustituye `192.168.1.0/24` por la subred real de tu red).*

#### Paso 3: Arrancar el daemon en PC A (WSL)
En la terminal de WSL de la PC A, activa el entorno virtual e inicia el servicio indicando tu IP real en `--listen-host` y tu subred en `--allow-cidr`:

```bash
cd /ruta/a/Jobsy
source .venv/bin/activate
jobsy-daemon --data-dir /tmp/jobsy-demo --socket-path /tmp/jobsy-demo.sock \
  --listen-host 192.168.1.50 --allow-cidr 192.168.1.0/24
```
*(Reemplaza `192.168.1.50` y `192.168.1.0/24` con los valores obtenidos en el Paso 1).*

En la consola deberás ver el mensaje de confirmación:
`[INFO] [Job: -] Acceso remoto habilitado en 192.168.1.50:8765 (redes permitidas: 192.168.1.0/24)`

Para comprobar en una segunda terminal de WSL en PC A que el socket TCP está escuchando en la IP específica (y no en `0.0.0.0`):
```bash
ss -ltn | grep 8765
```
Debe mostrar `192.168.1.50:8765`.

#### Paso 4: Verificar conectividad desde PC B
En la terminal de WSL (o Linux) de la **PC B**, comprueba que el puerto `8765` de la PC A es alcanzable:

```bash
nc -vz 192.168.1.50 8765
```
*(Sustituye `192.168.1.50` por la IP de la PC A).* Si la red y el firewall están bien configurados, responderá `Connection to 192.168.1.50 8765 port [tcp/*] succeeded!`.

#### Paso 5: Instalar el cliente CLI en PC B (WSL)
Dentro de la terminal de **WSL** de la PC B (no en CMD/PowerShell de Windows), clona el repositorio e instala Jobsy:

```bash
cd ~
git clone <URL_del_repo> Jobsy
cd Jobsy
python3 -m venv .venv
source .venv/bin/activate
pip install -e .
```

#### Paso 6: Ejecutar operaciones remotas desde PC B
Configura la variable de entorno `JOBSY_HOST` con la IP de la PC A para evitar escribir `--host` en cada comando:

```bash
export JOBSY_HOST=192.168.1.50
# Opcional si cambiaste el puerto por defecto: export JOBSY_PORT=8765

jobsy health
jobsy run -- bash -c "echo hola desde otro equipo"
jobsy list
jobsy status <ID>
jobsy output <ID>
jobsy run -- sleep 60
jobsy cancel <ID_del_sleep>
```
*(Sustituye `<ID>` por el identificador corto devuelto por `jobsy run`).*

En la consola del daemon de la **PC A** observarás en tiempo real la recepción de las peticiones remotas (`Solicitud v1 'run' procesada... [ReqID: cli-...]`), y si intentas conectarte desde una IP fuera del rango `--allow-cidr`, quedará registrada la advertencia de rechazo.

> **Nota sobre los comandos cortos en modo remoto:** Los puntos de entrada `list`, `status`, `cancel` y `execute` aceptan argumentos del subcomando correspondiente, por lo que para usarlos contra un servidor remoto debes configurar las variables `export JOBSY_HOST=<IP>` (y `JOBSY_PORT` si aplica), o bien invocar `jobsy --host <IP> <subcomando>`.

---

## Especificación del Protocolo IPC y Sockets

Jobsy utiliza dos transportes que convergen exactamente en la misma lógica de negocio (`JobManager`) y el mismo formato de datos JSON UTF-8:

1. **Transporte Local (Unix Domain Socket - `AF_UNIX`, `SOCK_STREAM`):**
   - Ruta por defecto: `/tmp/jobsy.sock` (configurable mediante `--socket-path` y `JOBSY_SOCKET_PATH`).
   - Intercambio directo de documento JSON UTF-8 por conexión.
2. **Transporte Remoto (TCP/IP - `AF_INET` / `AF_INET6`, `SOCK_STREAM`, Protocolo v1):**
   - Puerto por defecto: `8765` (configurable mediante `--listen-host` / `--listen-port` y `--host` / `--port`).
   - Utiliza enmarcado binario de mensajes (*framing*) sobre conexiones persistentes o por solicitud.

### 1. Enmarcado y Límites del Protocolo Remoto v1 (`src/protocol/messages.py`)
Cada mensaje enviado o recibido a través del socket TCP consta de:
- **Cabecera (4 bytes):** Entero sin signo de 32 bits en orden de red (*big-endian*, formato `!I`) que indica la longitud exacta en bytes del cuerpo JSON siguiente.
- **Cuerpo ($1$ a $1\,048\,576$ bytes):** Objeto JSON codificado en **UTF-8 sin BOM**.

#### Parámetros operativos y restricciones de seguridad
- **Tamaño máximo de mensaje:** `1 MiB` (`1,048,576` bytes). Los mensajes que excedan este límite se rechazan (`RESPONSE_TOO_LARGE` / `INVALID_LENGTH`), nunca se truncan.
- **Profundidad máxima JSON:** `16` niveles de contenedores anidados (`{}` / `[]`).
- **Validaciones estrictas JSON:** Se prohíben claves duplicadas en objetos, constantes no estándar (`NaN`, `Infinity`, `-Infinity`) y caracteres Unicode *lone surrogates* (`U+D800` a `U+DFFF`).
- **Tiempos de espera (*Timeouts*):**
  - `IDLE_TIMEOUT`: `30.0 s` esperando el primer byte entre solicitudes (cierra la conexión limpiamente sin error).
  - `MESSAGE_TIMEOUT`: `5.0 s` totales para recibir un mensaje completo una vez iniciado el primer byte (no se renueva por fragmento).
  - `SEND_TIMEOUT`: `5.0 s` para completar el envío de un mensaje.
  - `RESPONSE_TIMEOUT`: `30.0 s` de espera máxima en el cliente para recibir respuesta.

### 2. Estructura de Mensajes (Sobres v1)

#### Solicitud (*Request*)
Todo mensaje de solicitud remoto debe ser un objeto JSON con los siguientes campos base (sin campos adicionales no permitidos):
```json
{
  "version": 1,
  "request_id": "cli-a1b2c3d4e5f6",
  "action": "run",
  "command": ["sleep", "10"]
}
```
- `version` *(int, obligatorio)*: Debe ser exactamente `1`.
- `request_id` *(string, obligatorio)*: Identificador de correlación de 1 a 64 caracteres que cumpla `[A-Za-z0-9._:-]{1,64}`.
- `action` *(string, obligatorio)*: Una de las 6 operaciones soportadas: `"run"`, `"list"`, `"status"`, `"cancel"`, `"output"`, `"health"`.

#### Respuesta Exitosa (*OK Response*)
```json
{
  "version": 1,
  "request_id": "cli-a1b2c3d4e5f6",
  "status": "ok",
  "...campos específicos de la acción..."
}
```

#### Respuesta de Error Estructurada (*Error Response*)
Tanto el transporte local como el remoto devuelven errores estructurados en tres partes legibles (además de `version`, `request_id` y `code` en v1):
```json
{
  "version": 1,
  "request_id": "cli-a1b2c3d4e5f6",
  "status": "error",
  "code": "QUEUE_FULL",
  "operation": "run",
  "cause": "Cola llena: no hay capacidad disponible.",
  "suggestion": "Espere a que finalicen los trabajos actuales o aumente la capacidad de la cola."
}
```

### 3. Catálogo de Operaciones y Payloads

| Acción | Campos de Solicitud | Campos de Respuesta (`status: "ok"`) |
| --- | --- | --- |
| **`run`** | `command`: `list[str]` no vacía (sin caracteres `\x00`, `command[0]` no vacío). | `job_id`: UUID completo (`str`). |
| **`list`** | `status` *(opcional)*: `null` o uno de `"QUEUED"`, `"RUNNING"`, `"SUCCEEDED"`, `"FAILED"`, `"CANCELED"`. | `jobs`: Lista de objetos `{"id": str, "status": str, "command": list[str]}`. |
| **`status`** | `job_id`: UUID completo o prefijo hex de 8 a 32 caracteres. | `job`: Objeto con `id`, `command`, `status`, `received_at`, `started_at`, `finished_at` (UTC o `"-"`), `exit_code` (`int \| null`) y `diagnostic` (`str \| null`). |
| **`output`** | `job_id`: UUID completo o prefijo hex de 8 a 32 caracteres. | `job_id` (`str`), `job_status` (`str`), `stdout` (`str`), `stderr` (`str`). |
| **`cancel`** | `job_id`: UUID completo o prefijo hex de 8 a 32 caracteres. | `job_id` (`str`), `job_status` (`"CANCELED"`). |
| **`health`** | *(Sin parámetros adicionales)* | `health`: Objeto con `service_active` (`bool`), `storage_error` (`str \| null`), `running_count` (`int`), `running_jobs` (`list`), `queued_count` (`int`), `queued_jobs` (`list`), `recent_errors_count` (`int`), `recent_errors` (`list`). |

### 4. Códigos de Error Estables del Protocolo v1

| Código | Causa habitual | ¿Cierra conexión? |
| --- | --- | --- |
| `INVALID_ENCODING` | Bytes no válidos en UTF-8, presencia de BOM o caracteres *surrogate* aislados. | Sí |
| `INVALID_JSON` | JSON malformado, claves duplicadas, `NaN`/`Infinity` o profundidad $> 16$. | Sí |
| `INVALID_LENGTH` | Longitud declarada en cabecera de 4 bytes igual a `0` o $> 1\text{ MiB}$. | Sí |
| `INCOMPLETE_MESSAGE` | El par cerró el socket a mitad de la transmisión de un mensaje. | Sí |
| `READ_TIMEOUT` | Expiró el plazo de `5.0 s` para recibir el mensaje completo. | Sí |
| `UNSUPPORTED_VERSION` | Campo `version` distinto de `1`. | Sí |
| `UNKNOWN_ACTION` | Valor de `action` no reconocido. | No |
| `INVALID_REQUEST` | Faltan campos obligatorios, sobran campos no permitidos o formato de argumento inválido. | No (si el sobre es válido) |
| `QUEUE_FULL` | Se alcanzó `max_running` y `queue_capacity`. | No |
| `JOB_NOT_FOUND` | Ningún trabajo coincide con el UUID o prefijo proporcionado. | No |
| `AMBIGUOUS_JOB_ID` | El prefijo corto coincide con dos o más trabajos registrados. | No |
| `INVALID_JOB_STATE` | Intento de cancelar un trabajo que ya está en estado terminal (`SUCCEEDED`, `FAILED`, `CANCELED`). | No |
| `STORAGE_ERROR` | El servicio entró en modo *Fail-Closed* por un error de escritura en SQLite. | No |
| `SERVICE_UNAVAILABLE` | El daemon está en proceso de apagado o se alcanzó el límite de conexiones remotas. | No / Inmediato al rechazar |
| `RESPONSE_TOO_LARGE` | La salida (`stdout`/`stderr`) o el listado supera `1 MiB` al serializar la respuesta. | No |
| `INTERNAL_ERROR` | Error interno no esperado procesando la petición. | Sí |

---

## Observabilidad y Bitácoras

La bitácora centralizada del servicio se localiza en `$XDG_STATE_HOME/jobsy/jobsy.log` (típicamente `~/.local/state/jobsy/jobsy.log`, o dentro de `--data-dir` si se especifica). El archivo se crea con permisos estrictos `0600` (solo lectura/escritura para el propietario).

### Formato y Sanitización de los eventos registrados
Cada evento registrado incluye:
- **Marca de tiempo UTC con milisegundos:** `[YYYY-MM-DD HH:MM:SS.mmm UTC]`
- **Nivel de registro:** `[INFO]`, `[WARNING]`, `[ERROR]`
- **Identificador de trabajo:** `[Job: <UUID>]` (o `-` si es un evento del sistema)
- **Identificador de solicitud IPC:** `[ReqID: <id>]`, que permite correlacionar el ciclo de vida completo de una petición desde su recepción en el socket local o remoto hasta su resolución o rechazo.
- **Protección de datos sensibles (RNF-15):** La bitácora redacta automáticamente valores asociados a palabras clave como `password`, `secret`, `token`, `api_key`, `authorization` o cabeceras `Bearer`/`Basic` como `[REDACTADO]`, y registra únicamente el nombre base del ejecutable y el conteo de argumentos sin exponer sus valores en claro.

### Monitoreo en tiempo real
Para monitorear los eventos en tiempo real:

```bash
tail -f ~/.local/state/jobsy/jobsy.log
```

---

## Resolución de Problemas

- **`command not found`:** Activa el entorno; comprueba `command -v execute`, `command -v jobsy` y `command -v jobsy-daemon`. Confirma la instalación con `python -m pip show jobsy`. Si hay otro comando `execute`, comprueba su ruta.
- **Falta `venv`/`ensurepip`:** Instala el soporte `venv` de tu distribución (en Ubuntu, el paquete `python3-venv`) y vuelve a crear el entorno siguiendo sus instrucciones.
- **Error de instalación por red:** `pip` necesita acceso al backend de construcción `setuptools`, o una copia previamente disponible en tu entorno/caché.
- **Servicio no disponible (Local):** Comprueba la terminal del daemon y la existencia del socket. No inicies un segundo daemon ni elimines el socket de un servicio activo.
- **No se pudo comunicar con `HOST:PORT` (Remoto):**
  - Verifica que el daemon en PC A se haya iniciado con `--listen-host <IP_PRIVADA>` (no `127.0.0.1` si conectas desde otra máquina, ni `0.0.0.0`).
  - Comprueba que la IP del cliente pertenezca a alguna subred declarada en `--allow-cidr`.
  - En Windows + WSL2, confirma con `hostname -I` que el modo `mirrored` está activo (IP de red local, no `172.x`) y que el Firewall de Windows permite el puerto TCP `8765` en perfil `Private`.
  - Prueba la conectividad básica con `ping <IP_PC_A>` y `nc -vz <IP_PC_A> 8765`.
- **`JOBSY_PORT` o `--port` inválido:** Asegúrate de que el puerto sea un entero entre `1` y `65535` y que no tenga espacios o texto inválido.
- **`ModuleNotFoundError: src`:** Usa el Python del entorno donde instalaste Jobsy o ejecuta las formas heredadas desde la raíz del repositorio.
- **Trabajo desconocido después de reiniciar:** Comprueba que usas el mismo `--data-dir` y usuario. No se migran trabajos del daemon antiguo que solo existían en RAM.
- **Estructura de mensajes de error en la CLI:** Ante solicitudes hacia IDs inexistentes, filtros inválidos o cola llena, Jobsy responderá con un formato estructurado en tres partes:
  1. **Operación:** El subcomando evaluado.
  2. **Causa:** El motivo exacto por el cual falló la solicitud.
  3. **Acción sugerida:** Indicaciones claras para corregir el argumento o consultar alternativas.

> Para consultar la salida o errores producidos por un trabajo ejecutado, utilice `jobsy output ID_DEVUELTO`.

---

## Pruebas Seguras de los Adaptadores

Desde la raíz del clon, con el entorno activado:

```bash
python -B -m unittest discover -s test -p 'test_entry_points.py' -v
```

Estas pruebas usan IPC simulado y sustituyen el arranque del servidor. No se conectan a `/tmp/jobsy.sock`, no lo eliminan y no ejecutan trabajos reales.