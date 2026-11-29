# INC-005 — Pérdida del registro de conexiones remotas aceptadas

## 1. Identificación

- PR #135; RF-14 / RF-16; TC-223 y TC-255.
- Componente: `src/daemon/remote_server.py`.
- Detección: 29/11/2026, `b28405d` (integración QA `aa4ca50`).
- Severidad / prioridad propuestas: Media / Alta.
- Estado: corregido y revalidado por QA; pendiente de integración al producto.

## 2. Síntomas observados

EV-037: TC-223 FAIL; 13 PASS, 1 FAIL, rc 1. La conexión autorizada funciona, pero no aparece la IP aceptada en la bitácora. TC-223 había obtenido PASS en EV-031.

## 3. Hipótesis inicial

La eliminación del registro de aceptación durante las correcciones del desarrollador produjo una regresión de observabilidad.

## 4. Causa identificada

El diff de `32bd487..b28405d` elimina la llamada de logging previa al inicio del worker. El control de acceso continúa funcionando.

## 5. Corrección aplicada por QA

Se restauró exclusivamente la línea:

```python
logger.log("INFO", f"Conexión remota aceptada desde {ip}.")
```

Commit [efc1cfa](https://github.com/DeniceMorones/Jobsy/commit/efc1cfa9d936e615a432889e0fb83a85817bb4de), rama `alexia-test-pr135`, publicado en remoto. Una inserción, sin otras modificaciones de producto por QA.

## 6. Prueba de regresión y revalidación

- EV-037-INC-005-revalidation.txt: TC-223 PASS, 14/14 PASS, rc 0.
- EV-039: TC-247, TC-248, TC-255, TC-256, TC-260 PASS; IP real 192.168.100.151 registrada, rechazo por allowlist y apagado limpio comprobados.
- EV-040: 29/29 scripts PASS, 0 TIMEOUT, 69.82 s, rc 0.

## 7. Resultado final

Corregido y revalidado por QA en efc1cfa. La rama original del desarrollador aún no contiene esta corrección según las referencias verificadas; se incorporará mediante el PR de QA.

## 8. Conclusión

Se recuperó la trazabilidad de conexiones aceptadas sin fallos en la batería original evaluada. Se conservan las evidencias anteriores y posteriores a la corrección.

### Evidencias originales y de revalidación

- [EV-031 — Seguridad original](../evidence/avance-3/EV-031-remote-security-output.txt)
- [EV-037 — Detección de la regresión](../evidence/avance-3/EV-037-remote-security-revalidation-output.txt)
- [EV-037 — Revalidación de INC-005](../evidence/avance-3/EV-037-INC-005-revalidation.txt)
- [EV-039 — Revalidación LAN](../evidence/avance-3/EV-039-remote-lan-revalidation-output.txt)
- [EV-039 — Bitácora de conexiones aceptadas](../evidence/avance-3/EV-039-lan-accepted-daemon.txt)
- [EV-039 — Bitácora de conexiones rechazadas](../evidence/avance-3/EV-039-lan-rejected-daemon.txt)
- [EV-039 — Bitácora de apagado](../evidence/avance-3/EV-039-lan-shutdown-daemon.txt)
- [EV-040 — Regresión general](../evidence/avance-3/EV-040-regression-output.txt)
