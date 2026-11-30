# Registro de Incidente Crítico — Post-Mortem Consolidado (`#132`)

## 1. Resumen ejecutivo

Este documento consolida el análisis *post-mortem* de los incidentes registrados durante el desarrollo y la verificación de **Jobsy** (`INC-001` a `INC-005`), abarcando la trazabilidad en bitácora y red (`RF-14`, `RF-16`, `RNF-15`, `RNF-22`), el manejo de configuración y errores en la CLI (`RF-16`, `RF-17`, `RF-28`, `RNF-21`) y la gestión de conexiones y concurrencia de solicitudes en el servicio.

Aunque ninguno de los incidentes provocó caída total del daemon ni exposición de credenciales reales, se clasificaron con prioridad alta en el ciclo de verificación porque afectaban la observabilidad, la trazabilidad de solicitudes/conexiones, la sanitización de registros o la robustez del cliente ante entradas inválidas durante la evolución hacia el modelo de red.

---

## 2. Catálogo e impacto de los incidentes consolidados

| ID | Componente / Ámbito | Requisitos | Casos y evidencias clave | Síntoma y causa raíz | Estado y revalidación |
|---|---|---|---|---|---|
| `INC-001` | Bitácora y correlación IPC (`RNF-22`, PR #116) | `RNF-22` (`RF-14`) | `TC-119` (`TC-114`–`TC-120`); `EV-020`, `EV-021` | `ReqID` se generaba en la recepción de la solicitud, pero no se propagaba a todos los eventos posteriores del ciclo; corregido en `a5f22f6` | Resuelto y revalidado (`7/7 PASS` en `TC-114`–`TC-120`, `EV-020`) |
| `INC-002` (`OBS-05`) | CLI / configuración remota (`src/client/cli.py`, PR #135) | `RF-16`, `RF-17`, `RF-28`, `RNF-21` | `TC-213`; `EV-030`, `EV-030-INC-002-reproduction`, `EV-035`, `EV-036`, `EV-040` | `int(os.environ.get("JOBSY_PORT", ...))` se evaluaba al construir el *parser* (`build_parser`), provocando `ValueError` con traceback ante `JOBSY_PORT=abc`; corregido en `b28405d` | Corregido y revalidado en alcance original (`19/19 PASS` en `EV-036`, 4 reproducciones `PASS`); integración final pendiente |
| `INC-003` | Sanitización de bitácoras (`src/daemon/logger.py`, PR #135) | `RNF-15` | `TC-219`; `EV-031`, `EV-035`, `EV-037`, `EV-040` | La sanitización ocultaba `Bearer` pero dejaba el valor ficticio (`QA_FAKE_219`) porque la expresión regular capturaba solo el esquema; corregido en `b28405d` | Corregido y revalidado en alcance original (`EV-037` / `EV-040`); hallazgo pendiente en prueba extendida `TC-263` (`EV-038`) |
| `INC-004` (`OBS-07`) | Manejo de excepciones y *logging* (`src/daemon/dispatcher.py`, PR #135) | `RNF-15` | `TC-228` (`TC-227`); `EV-031`, `EV-035`, `EV-037`, `EV-040` | Excepciones internas registraban `str(error)` en bitácora, conservando un marcador ficticio (`QA_FAKE_INTERNAL_5828`) aunque la respuesta externa era genérica; corregido en `b28405d` | Corregido y revalidado en alcance original (`TC-227` y `TC-228` `PASS` en `EV-037` / `EV-040`); integración final pendiente |
| `INC-005` | Conexiones remotas TCP (`src/daemon/remote_server.py`, PR #135) | `RF-14`, `RF-16` | `TC-223`, `TC-255`; `EV-031`, `EV-037`, `EV-037-INC-005-revalidation`, `EV-039`, `EV-040` | El *diff* `32bd487..b28405d` eliminó el registro de aceptación de IP remota antes del *worker*, perdiendo trazabilidad de conexiones aceptadas; corregido por QA en `efc1cfa` | Corregido y revalidado (`14/14 PASS` en `EV-037-INC-005-revalidation`, `5/5 PASS` LAN en `EV-039`, `29/29` *scripts* `PASS` en `EV-040`); integración final pendiente |

---

## 3. Cronología general

- **PR #116 (`a5f22f6`):** Se detecta en `TC-119` que el `ReqID` no persiste en todo el ciclo de una solicitud; se corrige la propagación en *logging* y se revalida el bloque `TC-114` a `TC-120` con `7/7 PASS` (`EV-020`).
- **28/11/2026 — Primera revisión PR #135 (`32bd487`):** La batería y las pruebas de red/seguridad evidencian tres fallos (`TC-213` en `INC-002`, `TC-219` en `INC-003` y `TC-228` en `INC-004`), confirmados en `EV-030`, `EV-031` y `EV-035` (`27 PASS / 2 FAIL` en 29 *scripts*).
- **29/11/2026 — Correcciones de desarrollo y regresión de QA (`b28405d` / `aa4ca50`):** Se aplican los cambios del desarrollador para `INC-002`, `INC-003` e `INC-004`. Al revalidar seguridad (`EV-037`), surge la regresión `INC-005` (`TC-223` en `FAIL`) por haberse eliminado el registro de conexiones remotas aceptadas.
- **29/11/2026 — Corrección de regresión y revalidación final (`efc1cfa`):** QA restaura el registro de aceptación en `src/daemon/remote_server.py`. Las revalidaciones confirman `19/19 PASS` en CLI (`EV-036`), `14/14 PASS` en seguridad del alcance original (`EV-037-INC-005-revalidation`), `5/5 PASS` en LAN (`EV-039`) y `29/29` *scripts* `PASS` en la regresión general (`EV-040`).

---

## 4. Análisis transversal de causas raíz y concurrencia/red

1. **Acoplamiento en tiempo de inicialización (`INC-002`):** Evaluar variables de entorno de red (`JOBSY_PORT`) durante la construcción del *parser* de la CLI acopló comandos locales, ayuda y precedencia de argumentos a un valor remoto parseado prematuramente, generando errores no controlados.
2. **Cobertura parcial de formatos y mensajes en sanitización (`INC-003` e `INC-004`):** Las reglas de ocultación cubrían patrones acotados, pero esquemas de autorización con token separado (`Bearer <token>`) o mensajes libres de excepciones internas podían persistir en la bitácora si no se delimitaba el valor completo o se restringía el detalle registrado en excepciones.
3. **Regresiones colaterales durante refactorización de red (`INC-005`):** Al modificar el manejo de conexiones remotas y concurrencia de *workers* en `remote_server.py`, se perdió una línea de auditoría de red sin romper la lógica funcional ni el control de acceso, demostrando la necesidad de validar observabilidad tras cada ciclo de *fixes*.
4. **Propagación de contexto en el ciclo de vida (`INC-001`):** Mantener la correlación (`ReqID`) desde la recepción de la solicitud hasta las etapas posteriores de ejecución/registro es indispensable para diagnosticar incidencias en entornos concurrentes o remotos.

---

## 5. Lecciones aprendidas, estado pendiente y acciones preventivas

- **Integración pendiente:** La aprobación del alcance original del PR #135 queda condicionada a integrar `efc1cfa` mediante el PR de QA en la rama del producto, y el hallazgo complementario `TC-263` (`EV-038`, sanitización de `Digest` con datos ficticios) permanece abierto fuera del catálogo original de 260 casos.
- **Controles preventivos:**
  - Verificar en cada PR de red los puntos de *logging*, sanitización y trazabilidad de conexiones/solicitudes antes de aprobar o etiquetar una versión.
  - Conservar y ejecutar la batería de regresión (`python test/run_qa_suite.py`) y las pruebas de operación LAN/VPN tras cualquier ajuste en sockets, configuración o concurrencia.
  - Mantener las evidencias originales y de revalidación (`EV-001` a `EV-040`) como respaldo auditable para la entrega final y la defensa técnica.