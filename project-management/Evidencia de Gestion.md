# Evidencia de Gestión — Jobsy

## 1. Datos generales del proyecto

Este documento reúne la evidencia de cómo se gestionó y coordinó el proyecto Jobsy durante los Avances 1, 2 y 3.

| Campo | Detalle |
| --- | --- |
| Nombre del proyecto | Jobsy |
| Objetivo | Proporcionar una herramienta sencilla en Linux que, mediante una interfaz de línea de comandos y un daemon, permita ejecutar tareas de forma concurrente con monitoreo en tiempo real, cancelación de procesos, persistencia de historial y recuperación confiable ante interrupciones.&#32; |
| Alcance por avance | Avance 1: Local MVP y Technical Review 1.&#32; Avance 2: Concurrencia, persistencia y robustez.&#32; Entrega Final: JobRunner Network Edition |
| Repositorio | <https://github.com/DeniceMorones/Jobsy> |
| Periodo del proyecto | 31 de agosto al 30 de noviembre |
| Institución / materia / profesor | CUCEI / Programación de Sistemas Avanzados / Jorge Ernesto López Arce Delgado |

## 2. Equipo, roles y responsabilidades

El equipo cuenta con 4 integrantes, cada uno con una responsabilidad y rol claro.

| Integrante | Rol | Responsabilidad principal |
| --- | --- | --- |
| Benjamín | Arquitecto | Responsable de definir la estructura técnica del proyecto, incluyendo la organización del repositorio, directorios y convenciones de desarrollo. También participa en la definción de la arquitectura del sistema y en la documentación de las decisiones técnicas mediante ADR. |
| Denice | Backend Developer | Responsable del desarrollo del núcleo de ejecución Jobsy, incluyendo la administración de procesos, concurrencia, monitoreo y cancelación de trabajos. También desarrolla y mantiene la CLI y las funcionalidades relacionadas con la ejecución o administración remota. |
| Jocelyn | Project Manager | Coordina el seguimiento del proyecto, supervisa avances y entregables, da seguimiento a los acuerdos técnicos y mantiene actualizada la documentación necesaria, incluyendo guías de tecnicas, guias de usuario y README principal. Además tambien participa en el área de backend como soporte cuando es necesario debido a cargas de trabajo.&#32; |
| Alexia | QA y Certificación | Responsable de validar la calidad y funcionamiento del sistema mediante la definición y ejecución de casos de prueba. Genera evidencias identificadas mediante códigos TC-XXX, registra resultados e incidencias, y verifica que las funcionalidades cumplan con los criterios establecidos antes de su liberación |

## 3. Metodología, herramientas y canales de coordinación

El trabajo se organizó por avances, con issues que agrupan requisitos (RF/RNF), ramas por rol y revisiones de todos los integrantes antes de cada merge.

| Aspecto | Cómo se gestionó |
| --- | --- |
| Organización del trabajo | Cada avance se dividió en varias categorías principales, las cuales se registraron como issues padre en GitHub. A cada issue padre se le asoció sub-issues que hacen referiencias a requisitos RF/RNF y documentacion necesaria para cumplir con lo establecido.&#32; |
| Flujo en Git | Se cuenta con la rama Main para producción y rama Dev para el desarrollo.&#32;<br>En etapas tempranas del proyecto cada integrante contó con una rama personal para coordinar el trabajo en equipo:<br>• alexia-dev<br>• denice-dev<br>• naomi-dev<br>• benjamin-dev<br>En entregas posteriores se tuvo que integrar una rama por cada PR a realizar siguiendo el siguiente formato de nombramiento:&#32;<br>• Código: feat/-Descripción del cambio<br>• Testing: test/-Descripción del test |
| Seguimiento | \[GitHub Issues / Projects / tablero\] |
| Comunicación | Se implementarón dos metodos de comunicación:<br>• WhatsApp: chat grupal en el  que manteniamos comunicación activa durante toda la semana.<br>• Teams: reuniones 1 vez a la semana para organización de entregables y aclaración de dudas. |
| Cadencia de reuniones | Se realizaron reuniones semanales de seguimiento, programadas habitualmente los miércoles a las 22:00 horas, con ajustes ocasionales de día u horario sujetos a la disponibilidad de los integrantes. |
| Documentación | ADRs, Change Requests, bitácoras de uso de IA y matriz de trazabilidad |
| Criterio de "terminado" | Requisito implementado, casos de prueba exitosos y con PR aprobado |

## 4. Avance 1

Resumen: Entregado el 2 de octubre, se consolidó un núcleo local funcional de Jobsy con ejecución en procesos separados, gestión básica del ciclo de vida de trabajos y documentación inicial de arquitectura y pruebas.

| Dato | Detalle |
| --- | --- |
| Periodo | 22 de septiembre al 2 de octubre |
| Objetivo del avance | Desarrollar un MVP local funcional que el ciclo de vida básico de los trabajos en procesos independientes (envío, consulta, listado, cancelación y obtención de código de salida), respaldado por una arquitectura inicial y una estructura inicial y una estructura de ingeniería reproducible.&#32; |
| Issues principales | • Avance 1.1 - Gestión básica de trabajos #5<br>• Avance 1.2 Ciclo de vida y consulta de trabajos #6<br>• Avance 1.3 Cancelación y operación básica #7<br>• Avance 1.4 Ingeniería y evidencia del MVP #8 |
| Fecha de entrega real | 2 de octubre |
| Resultado | La entrega se realizó el 2 de octubre teniendo el proyecto en dev, se subió al main el dia de la revisión técnica. |

### Asignaciones y entregables

| Integrante | Requisitos o tareas (con #sub-issue) | Entregable | Fecha comprometida | Fecha real |
| --- | --- | --- | --- | --- |
| Benjamín | Avance 1.2<br>• RF-06<br>Avance 1.4<br>• sub-issue #40<br>• sub-issue #42<br>• sub-issue #43<br>• sub-issue #46<br>• sub-issue #50 | • Estructura mínima del repositorio<br>• Arquitectura inicial del MVP Local<br>• Modelo Preliminar de estados<br>• ADR iniciales | • Avance 1.2: entre la tercera y cuarta semana de septiembre<br>• Avance 1.4: entre la tercera y cuarta semana de septiembre. | 2 de octubre |
| Denice | Avance 1.1<br>• RF-01 #30<br>• RF-02 #31<br>• RF-04 #32<br>Avance 1.2<br>• RF-07 #34<br>• RF-08 #35<br>• RF-09 #36 | • Recepción de comandos y generacion de job\_id #30<br>• Validación de solicitudes y manejo de errores de entrada #31<br>• Ejecución concurrente en procesos separados sin bloquear al daemon.<br>• Registro de tiempos de ejecución y código de salida #36<br>• Consulta individual de estado y metadatos por ID #35<br>• Listado de trabajos con filtro por estado #36 | • Avance 1.1: tercera semana de septiembre<br>• Avance 1.2: entre la tercera y cuarta semana de septiembre | 27 de septiembre |
| Jocelyn | Avance 1.3<br>• RF-10 #37<br>• RF-15 #38<br>• RF-17 #39<br>Avance 1.4<br>• sub-issue #41<br>• sub-issue #44<br>• sub-issue #45<br>• sub-issue #50 | • Cancelación de trabajos pendientes o activos #37<br>• Inicio y cierre controlado del daemon #38<br>• Ayuda integrada y códigos de salida estándar en CLI #39<br>• README inicial #41<br>• Asignación de responsabilidades #44<br>• Cronograma actualizado #45<br>• Consolidación de AI-LOG #50 | • Avance 1.3: cuarta semana de septiembre<br>• Avance 1.4: entre la tercera y cuarta semana de septiembre. | Avance 1.3:&#32; 28 de septiembre Avance 1.4: 2 de octubre |
| Alexia | Avance 1.4<br>• sub-issue #47<br>• sub-issue #48<br>• sub-issue #49<br>• sub-issue #51 | • Primeros casos de prueba #47<br>• Script inicial #48<br>• Matriz de trazabilidad #49<br>• Evidencias #51 | • Avance 1.4: entre la tercera y cuarta semana de septiembre. | 2 de octubre |

### Seguimiento

- Desviaciones respecto al plan y cómo se corrigieron: Debido a que las entregas en este avance se llevaron a cabo por semanas sin fechas claras para cada integrante, hubo un atraso con respecto a algunas entregas del plan origina. La solución fue enlistar lo faltante por orden de prioridad para realizarlo lo antes posible.
- Decisiones tomadas por el equipo: se hizo la promesa de asignar fechas rigurosas para entregables de cada integrante en entregas futuras.
- Evidencias (ver sección 13): \[capturas de issues, PR y reuniones\]

## 5. Avance 2

Resumen: Entregado el 30 de octubre, se logró un JobRunner local robusto con cola y concurrencia limitada, escalamiento de cancelación, persistencia atómica y recuperación tras reinicios.

| Dato | Detalle |
| --- | --- |
| Periodo | 7 de octubre al 30 de octubre |
| Objetivo del avance | Demostrar un JobRunner local integrado capaz de gestionar múltiples trabajos de forma concurrente, controlar la saturación y cancelación de tareas, y mantener la consistencia del estado y la recuperación ante fallos o reinicios. |
| Issues principales | • Avance 2.1 Cola y concurrencia #9<br>• Avance 2.2 Salidas, persistencia y recuperación #10<br>• Avance 2.3 Cancelación y condiciones de conflicto #11<br>• Avance 2.4 Observabilidad y robustez #12<br>• Avance 2.5 Configuración, operación y calidad local #13 |
| Fecha de entrega real | 30 de octubre |
| Resultado | Proyecto entregado en tiempo y forma |

### Asignaciones y entregables

| Integrante | Requisitos o tareas (con #issue) | Entregable | Fecha comprometida | Fecha real |
| --- | --- | --- | --- | --- |
| Benjamín | Avance 2.1<br>• RF-03 #52<br>• RF-05 #23<br>• RNF-07 #26<br>Avance 2.2<br>• RF-12 #56<br>• RF-13 #57<br>• RNF-11 #60<br>• RNF-28 #61<br>Avance 2.5<br>• RF-16 #72<br>• RNF-01 #74<br>• RNF-17 #77<br>• RNF-18 #78 | • Cola de espera, límite configurable de trabajos simultáneos y control de concurrencia (RF-03, RF-05, RNF-07).<br>• Conservación y recuperación de historial tras reinicios con escrituras atómicas (RF-12, RF-13, RNF-11, RNF-28).<br>• Parámetros de configuración, ejecución en Linux, código modular y documentación de interfaces y ADRs (RF-16, RNF-01, RNF-17, RNF-18). | 14 de octubre al 18 de octubre | 17 de octubre |
| Denice | Avance 2.1<br>• RNF-04 #25<br>Avance 2.2<br>• RF-11 #55<br>• RNF-06 #58<br>• RNF-10 #59<br>Avance 2.3<br>• RF-26 #63<br>• RF-29 #24<br>• RF-30 #65<br>Avance 2.4<br>• RNF-09 #27<br>• RNF-30 #29 | • Soporte de al menos 3 trabajos simultáneos y captura separada de `stdout` y `stderr` (RNF-04, RF-11).<br>• Soporte de 500+ registros sin pérdida de metadatos y sin reportar procesos huérfanos como `RUNNING` tras reinicio (RNF-06, RNF-10).<br>• Cancelación concurrente coherente, detección de fallos con liberación de recursos y escalamiento de trabajos colgados (RF-26, RF-29, RF-30).<br>• Aislamiento de fallas entre trabajos y prevención de procesos huérfanos ante fallos del servicio (RNF-09, RNF-30). | 19 de octubre al 21 de octubre | 21 de octubre |
| Jocelyn | Avance 2.1<br>• RF-25 #53<br>• RNF-29 #54<br>Avance 2.3<br>• RF-27 #64<br>Avance 2.4<br>• RF-14 #66<br>• RF-23 #67<br>• RF-28 #68<br>• RNF-08 #69<br>• RNF-27 #70<br>Avance 2.5<br>• RF-24 #73<br>• RNF-21 #81<br>• RNF-22 #82<br>• RNF-23 #83 | • Rechazo explícito por capacidad de cola y contrapresión ante límites de cola, memoria o descriptores (RF-25, RNF-29).<br>• Definición semántica y manejo de solicitudes duplicadas o reenviadas (RF-27).<br>• Bitácora con marca temporal, ID y correlación solicitud-trabajo, resumen de salud, errores con causa/acción y consistencia ante desconexiones o fallos (RF-14, RF-23, RF-24, RF-28, RNF-08, RNF-21, RNF-22, RNF-27).<br>• Actualización de Guía de Usuario, seguimiento de entregables, AI-LOG, Registro de Riesgos, Issues y cronograma (RF-23). | 23 de octubre al 26 de octubre | 25 de octubre |
| Alexia | Avance 2.2&#32;<br>• RNF-31 #62<br>Avance 2.4&#32;<br>• RNF-33 #71<br>Avance 2.5&#32;<br>• RNF-02 #75<br>• RNF-03 #76<br>• RNF-19 #79<br>• RNF-20 #80 | • Verificación de recuperación distinguiendo estados de trabajos y pruebas de estrés con liberación de recursos (RNF-31, RNF-33).<br>• Construcción desde clon limpio, ejecución sin `root`, compilación sin advertencias y verificación automatizada con un comando (RNF-02, RNF-03, RNF-19, RNF-20).<br>• Casos de prueba `TC-XXX`, matriz de trazabilidad, reporte de incidente técnico y evidencia de ejecución para TR2. | 27 de octubre al 30 de octubre | 28 de octubre |

### Seguimiento

- Correcciones recibidas del Avance 1 y cómo se atendieron:  se nos hizo una corrección con respecto a como implementabamos la ejecucion de comandos, ya que dependiamos del comando python. Implementamos comandos directos de linux sin necesidad de utilizar python, manteniendo compatibilidad.
- Desviaciones respecto al plan y cómo se corrigieron: si bien hubo una mejora en la implementación de actividades, hubo un retraso de una semana debido a falta de comunicación. Se tuvieron que recorrer las fechas asignadas para poder entregar el trabajo en tiempo y forma.
- Decisiones tomadas por el equipo: se hizo la promesa de no dejar deatendido el chat grupal para no volver a tener complicaciones.
- Evidencias (ver sección 13): \[capturas de issues, PR y reuniones\]

## 6. Avance 3 (Entrega Final)

Resumen: El Avance 3 migra JobRunner de operación local a un servicio de red con cliente remoto, seguridad LAN/VPN y entrega final. Se trabajó en ventanas escalonadas por rol, del 12 de noviembre al 1 de diciembre.

### Calendario de fases

| Dato | Detalle |
| --- | --- |
| Periodo | 12 de noviembre al 1 de diciembre |
| Objetivo del avance | Consolidar una versión completa, reproducible y verificable de Jobsy que integre la operación local previa con acceso remoto sobre red restringida (LAN/VPN), manejo seguro de clientes y protocolo, trazabilidad integral y validación lista para demostración y defensa técnica.&#32; |
| Issues Principales | • Avance 3.1 Servicio de red y cliente remoto #14<br>• Avance 3.2 Protocolo de comunicación #15<br>• Avance 3.3 Desconexiones y múltiples clientes #16<br>• Avance 3.4 Seguridad y acceso remoto #17<br>• Avance 3.5 Verificación final #20<br>• Avance 3.6: Entregables Finales y Documentación #120 |
| Fecha de entrega real | 1 de diciembre |
| Resultado | Proyecto en espera de revisión final |

### Asignaciones y entregables

| Integrante | Requisitos o tareas (con #issue) | Entregables | Fecha comprometida | Fecha real |
| --- | --- | --- | --- | --- |
| Benjamín | Avance 3.2&#32;<br>• RF-21 #86<br>• RNF-14 #19<br>• RNF-24 #87<br>• RNF-32 #88<br>Avance 3.4&#32;<br>• RF-20 #90<br>• RNF-12 #91<br>• RNF-13 #92<br>• RNF-16 #94<br>Avance 3.6<br>• ADRs completos y actualizados #123<br>• Change Request y Análisis de Impacto #125 | • **Protocolo:** Mensajes delimitados y validados, tolerantes a fragmentación/lecturas parciales, con control de versiones y todas las operaciones (RF-21, RNF-14, RNF-24, RNF-32).<br>• **Seguridad:** Acceso restringido a LAN/VPN y `localhost` (sin interfaces públicas por defecto), mínimo privilegio y modelo de amenazas (RF-20, RNF-12, RNF-13, RNF-16).<br>• **Documentación:** ADRs de red, concurrencia y seguridad LAN/VPN, más *Change Request* con análisis de impacto (#123, #125). | 16 de noviembre al 19 de noviembre | 18 de Noviembre |
| Denice | Avance 3.1&#32;<br>• RF-18 #84<br>• RF-19 #85<br>Avance 3.3&#32;<br>• RF-22 #89<br>Avance 3.4&#32;<br>• RNF-15 #93<br>• RNF-26 #95<br>Avance 3.5&#32;<br>• RNF-25 #28<br>• RNF-05 #96 | • **Cliente y servicio remoto:** Operaciones completas desde otro equipo (enviar, consultar estado/salud, listar, obtener salidas y cancelar) con misma semántica local y remota (RF-18, RF-19).<br>• **Desconexiones:** Manejo seguro de desconexiones de clientes sin afectar el servicio ni los trabajos (RF-22).<br>• **Seguridad en red y logs:** Sin secretos ni datos sensibles en registros, y demostración remota solo en LAN o VPN (RNF-15, RNF-26).<br>• **Cierre y rendimiento:** Liberación de sockets, descriptores y procesos hijos al cerrar, y consulta de estado en menos de un 1 s con 100 trabajos (RNF-25, RNF-05). | 20 de noviembre al 24 de noviembre | 27 de Noviembre |
| Jocelyn | Avance 3.5<br>• RNF-34 #97<br>Avance 3.6&#32;<br>• Informe de Lanzamiento y Etiquetado #121<br>• Guía de Usuario y Guía Técnica #122<br>• Consolidación de uso de IA #124<br>• README.md Principal #129<br>• Evidencia de Gestión #130<br>• Defectos y Limitaciones #131<br>• Registro de Incidente Crítico #132 | • **Riesgos y verificación:** Análisis de riesgo y prueba asociada para cambios en seguridad, consistencia o recuperación (RNF-34).<br>• **Documentación y liberación:** *Release* etiquetado y *Release Notes*, guías de usuario y técnica (cliente remoto, CLI, red y protocolo IPC/Sockets), `README.md` y consolidación de uso de IA (#121, #122, #124, #129).<br>• **Gestión, calidad y post-mortem:** Evidencia de gestión del equipo, defectos/limitaciones y análisis post-mortem de incidente crítico (#130, #131, #132). | 22 de noviembre al 28 de noviembre | Pendiente |
| Alexia | Avance 3.6&#32;<br>• Matriz de Trazabilidad y Resultados PASS/FAIL #126<br>• Script de Verificación y Pruebas Automatizadas #127<br>• Evidencia de Operación y Verificación Cruzada #128<br> | • **Trazabilidad y verificación:** Matriz de trazabilidad RF/RNF con resultados `PASS`/`FAIL`, actualización de `verify.sh` y pruebas automatizadas en modo local y remoto (#126, #127).<br>• **Evidencia y revisión cruzada:** Logs, ejecución en LAN/VPN y documentación de *Peer Review* (#128).<br>• **Certificación final de QA:** Pruebas de integración remota y estrés de sockets, ejecución limpia de `verify.sh` y reporte cruzado `PASS`/`FAIL` de la versión etiquetada. | 26 de noviembre al 30 de noviembre  | Pendiente... |

### Seguimiento

- Correcciones previas atendidas: se nos hizo una corrección respecto a los IDs, estos tienen que ser más cortos para facilitar al usuario la busqueda de trabajos. Dicha corrección fue atendida por Benjamín.
- Desviaciones de fechas y cómo se resolvieron: Presentamos un atraso debido a problemas con la implementación de red. Mientras buscabamos alternativas fuimos adelantando toda la documentación posible para que el atraso no fuera mayor.&#32;
- Resultado final: \[versión etiquetada, verify.sh en verde, matriz PASS/FAIL\]

## 7. Registro de reuniones y acuerdos

| Fecha | Avance | Asistentes | Temas tratados | Acuerdos |
| --- | --- | --- | --- | --- |
| 23/09/26 | 1 | • Rico Morones, Denice Estefania<br>• Jocelyn Naomi Ibarra Bravo<br>• Benjamín Fletes<br>• Alexia Gomez | • Revisión de lo realizado hasta la fecha para el Avance 1 (repositorio, roles, `README.md`, cronograma, *issues*, estructura de carpetas, `.gitignore`, requerimientos y *merge* inicial).<br>• Asignación de tareas para la siguiente iteración<br>• Revisión de un *pull request* pendiente. | • Alexia revisará y hará *merge* del PR pendiente.<br>• Cada integrante ejecutará las tareas asignadas y se dará seguimiento en la próxima reunión semanal. |
| 30/09/26 | 1 | • Rico Morones, Denice Estefania<br>• Jocelyn Naomi Ibarra Bravo<br>• Benjamín Fletes<br>• Alexia Gomez | • Avances en gestión básica de trabajos, cancelación, cierre controlado, estructura del repositorio, arquitectura MVP, documentación y plan/matriz de pruebas.<br>• Pruebas básicas del Avance 1, revisión de PRs y pruebas entre ramas.<br>• Guardado de transcripciones/minutas de reuniones en el repositorio. | • Probar y aprobar PRs antes de hacer *merge* (iniciando por los PRs pendientes).<br>• Crear una carpeta para reuniones/transcripciones dentro de documentación y subir las minutas.<br>• Completar los pendientes y pruebas restantes para cerrar el avance. |
| 8/10/26 | 2 | • Rico Morones, Denice Estefania<br>• Jocelyn Naomi Ibarra Bravo<br>• Benjamín Fletes<br>• Alexia Gomez | • Secuencia de trabajo para el Avance 2, alcance local (dejando redes/LAN/VPN para la entrega final) y fecha límite del 30 de octubre.<br>• Implementación de consola/demonio, concurrencia y persistencia de metadatos, y cotejo de requisitos contra Classroom.<br>• Gestión de tiempos, avisos de PRs para evitar acumulaciones y organización de transcripciones/registro de uso de IA. | • Seguir el orden de trabajo acordado e iniciar primero con la consola/demonio y la estructura del Avance 2.<br>• Avisar al abrir un PR para revisarlo y aceptarlo de forma ordenada, y validar avances contra Classroom.<br>• Usar Trello para el control interno de tiempos, organizar transcripciones/documentos de apoyo y pedir revisión anticipada al docente si se termina antes de tiempo. |
| 15/10/26 | 2 | • Rico Morones, Denice Estefania<br>• Jocelyn Naomi Ibarra Bravo<br>• Alexia Gomez | • Revisión del PR previo de Benjamín y plazos para el Avance 2 (a dos semanas de la entrega).<br>• Estimación de días por fase en el plan secuencial, adelanto paralelo de tareas/investigación y ajuste del formato de minutas de reuniones.<br>• Flujo de ramas por Pull Request, convención de nombres y revisión rápida de PRs. | • Fijar el domingo como límite máximo para los cambios de Benjamín, definir días estimados por fase y revisar PRs lo antes posible.<br>• Usar una rama por cada PR (incluyendo pruebas) siguiendo un estándar de nombres acordado.<br>• Actualizar las minutas de reuniones con contexto, resumen y asistentes conforme a lo pedido por el docente. |
| 21/10/26 | 2 | • Rico Morones, Denice Estefania<br>• Jocelyn Naomi Ibarra Bravo<br>• Benjamín Fletes<br>• Alexia Gomez | • Avances en colas FIFO, concurrencia, persistencia en SQLite, manejo de hasta 500 trabajos, separación de `stdout`/`stderr`, cancelaciones sin duplicados, grupos de procesos y `SIGTERM` con espera de 2 segundos.<br>• Mejoras en CLI/`pyproject.toml`, arquitectura/ADRs, 18 pruebas del PR de Benjamín, revisión del PR de Denice y organización de resultados en el Canva.<br>• Actualización de transcripciones, guía de usuario, cronograma y formato/registros de uso de IA (evaluando incluir *prompts* resumidos). | • Alexia concluirá las pruebas del PR de Benjamín y avanzará con las del PR de Denice&#32;<br>• Jocelyn probará el PR de Denice, revisará/actualizará la guía de usuario y el cronograma, y continuará con la última parte del backend al avanzar las pruebas.<br>• El equipo mantendrá actualizado el registro de uso de IA (seleccionando *prompts* breves/adecuados para no saturar el documento). |
| 5/11/26 | 3 | • Rico Morones, Denice Estefania<br>• Jocelyn Naomi Ibarra Bravo<br>• Benjamín Fletes<br>• Alexia Gomez | • Seguimiento asíncrono por WhatsApp para arrancar la entrega final ante falta de disponibilidad simultánea.<br>• Revisión de la matriz de roles en `dev`, plazos de hasta 3 días para tareas técnicas y trabajo paralelo en documentación y pruebas.<br>• Dinámica de revisión cruzada en Classroom (por confirmar con el docente) y actualización pendiente del `AI-LOG`. | • Se coincidió en manejar plazos de 3 dias maximo para los entregables técnicos individuales de Denice y Benjamín, mientras que Naomi y Alexia trabajan de forma paralela en documentación y pruebas.<br>• El equipo acordó consultar con el profesor acerca de la revisión cruzada y su propósito el martes siguiente.<br>• Benjamin y Denice quedaron comprometidos a corregir sus registros de la IA antes de arrancar de lleno con la codificación de la entrega final. |
| 12/11/26 | 3 | • Rico Morones, Denice Estefania<br>• Jocelyn Naomi Ibarra Bravo<br>• Benjamín Fletes<br>• Alexia Gomez | • Cambio de seguimiento a chat grupal por falta de disponibilidad simultánea.<br>• Enfoque de conectividad remota/VPN frente a alternativas locales/APIs y logística/participantes para pruebas entre equipos físicos.<br>• Estado pendiente de la calificación del avance anterior en Classroom. | • Se dejó abierta la definición técnica a lo que resulte más conveniente y práctico para los desarrolladores del equipo.&#32;<br>• Se señaló la necesidad de definir qué integrantes realizarán las pruebas de conexión entre computadoras y la logística de llevar equipos físicos.&#32;<br>• Se verificó que hasta el cierre del hilo ningún integrante había recibido la calificación publicada en classroom del avance anterior. |
| 18/11/26 | 3 | • Rico Morones, Denice Estefania<br>• Jocelyn Naomi Ibarra Bravo<br>• Benjamín Fletes<br>• Alexia Gomez | • Avances del Avance 3: protocolo de red (delimitación, versiones, fragmentación, IDs cortos de 8 caracteres), seguridad LAN/VPN, modelo de amenazas, ADRs, *Change Request*, sub-*issues*, matriz de roles y pruebas del PR de Benjamín.<br>• Transición a conexión remota, múltiples clientes, desconexiones, seguridad y liberación de recursos, además de la entrega de documentación final y calificación pendiente.<br>• Dinámica de la entrega final: pruebas entre equipos/respaldo en video, presentación en Canva y defensa individual. | • Aprobar y hacer *merge* en orden (primero el PR de Benjamín, luego el de Alexia) y continuar con la implementación y pruebas de conexión remota y documentación final.<br>• Realizar pruebas previas entre equipos (y grabar video de respaldo) para la demostración en el salón.<br>• Reutilizar la base de la presentación en Canva y preparar un temario/guía de apoyo para la defensa individual sin abarcar temas no probados. |
| 25/11/26 | 3 | • Rico Morones, Denice Estefania<br>• Jocelyn Naomi Ibarra Bravo<br>• Benjamín Fletes<br>• Alexia Gomez | • Seguimiento asíncrono por WhatsApp ante falta de disponibilidad coincidente y limitaciones para grabar la llamada.<br>• Plazo límite del domingo para los registros de IA, seguimiento de pruebas/PRs y orden final de integración a `main` (cerrando con el PR de lanzamiento y etiquetado).<br>• Dudas técnicas y apoyo sobre la ejecución y clonación del repositorio en una segunda computadora para pruebas remotas. | • se acordó dejar constancia de la coordinación y los acuerdos del día directamente mediante este reporte escrito.&#32;<br>• Se fijó el domingo como fecha límite para que los registros de inteligencia artificial quedarán concluidos.&#32;<br>• El PR de Naomi será el último en integrarse ya que es el que contiene el informe de lanzamiento y etiquetado.&#32;<br>• Se buscará orientación para aclarar si está permitido clonar el repositorio en una segunda computadora para la conexión remota del cliente. |

## 8. Trazabilidad de issues, commits y PRs

Los integrantes realizaban la totalidad de sus actividades  asignadas de todos los avances por turnos según fuera lo más ideal, a excepcion del QA que iba trabajando a la par de los demás integrantes.

| Avance | Issue Padre | Responsable/s | PRs donde se referencía | Fecha de merge |
| --- | --- | --- | --- | --- |
| 1 | Avance 1.1 - Gestión básica de trabajos #5 | Denice | feat: implementar gestión básica de trabajos \[RF-01, RF-02, RF-04, RF-07, RF-08, RF-09\]**- #101** | 2 de octubre |
| 1 | Avance 1.2 Ciclo de vida y consulta de trabajos #6 | Benjamín Denice | Benjamín<br>• docs: arquitectura y documentación técnica del MVP \[#40, #42, #43, #46\]**- #103**<br>Denice<br>• feat: implementar gestión básica de trabajos \[RF-01, RF-02, RF-04, RF-07, RF-08, RF-09\]**- #101** | 2 de octubre |
| 1 | Avance 1.3 Cancelación y operación básica #7 | Jocelyn | feat: implementar cancelación y operación básica \[RF-10, RF-15, RF-17\]**- #102** | 2 de octubre |
| 1 | Avance 1.4 Ingeniería y evidencia del MVP #8 | Benjamín Jocelyn Alexia | Benjamín<br>• docs: arquitectura y documentación técnica del MVP \[#40, #42, #43, #46\]**- #103**<br>Jocelyn<br>• feat: implementar cancelación y operación básica \[RF-10, RF-15, RF-17\]**- #102**<br>Alexia<br>• docs(QA): actualiza documentacion, trazabilidad y evidencias del Avance 1**- #105**<br>• docs(QA): actualiza pruebas, evidencias y trazabilidad del PR #104**- #106** | 2 de octubre #103 , #105 y #102 5 de octubre #106 |
| 2 | Avance 2.1 Cola y concurrencia #9 | Benjamín Denice Jocelyn | Benjamín<br>• feat(cli): Agregar comandos directos de Jobsy**- #109**<br>• feat(arquitectura): Concurrencia, persistencia y configuración - Avance 02**- #110**<br>Denice<br>• feat: job lifecycle management \[RNF-06, RF-11, RF-26, RF-29, RNF-30, RF-30, RF-09\]**- #114**<br>Jocelyn<br>• feat: queue-robustness-and-observability \[RF-14, RF-23, RF-24, RF-25, RF-27, RF-28, RNF-08, RNF-21, RNF-22, RNF-23, RNF-27, RNF-29\]**- #116** | 17 de octubre #109 18 de octubre #110 23 de octubre #114 30 de octubre #116 |
| 2 | Avance 2.2 Salidas, persistencia y recuperación #10 | Benjamín Denice Alexia | Benjamín<br>• feat(arquitectura): Concurrencia, persistencia y configuración - Avance 02**- #110**<br>Denice<br>• feat: job lifecycle management \[RNF-06, RF-11, RF-26, RF-29, RNF-30, RF-30, RF-09\]**- #114** | 18 de octubre #110 23 de octubre #114  |
| 2 | Avance 2.3 Cancelación y condiciones de conflicto #11 | Denice Jocelyn | Denice<br>• feat: job lifecycle management \[RNF-06, RF-11, RF-26, RF-29, RNF-30, RF-30, RF-09\]**- #114**<br>Jocelyn<br>• feat: queue-robustness-and-observability \[RF-14, RF-23, RF-24, RF-25, RF-27, RF-28, RNF-08, RNF-21, RNF-22, RNF-23, RNF-27, RNF-29\]**- #116** | 23 de octubre #114 30 de octubre #116 |
| 2 | Avance 2.4 Observabilidad y robustez #12 | Denice Jocelyn Alexia | Denice<br>• feat: job lifecycle management \[RNF-06, RF-11, RF-26, RF-29, RNF-30, RF-30, RF-09\]**- #114**<br>Jocelyn<br>• feat: queue-robustness-and-observability \[RF-14, RF-23, RF-24, RF-25, RF-27, RF-28, RNF-08, RNF-21, RNF-22, RNF-23, RNF-27, RNF-29\]**- #116** | 23 de octubre #114 30 de octubre #116 |
| 2 | Avance 2.5 Configuración, operación y calidad local #13 | Benjamín Alexia Jocelyn | Benjamín<br>• feat(arquitectura): Concurrencia, persistencia y configuración - Avance 02**- #110**<br>Alexia (testings de los PRs del avance 2)<br>• testing: test/RF16 - testing parcial de socket UNIX configurable**- #111**<br>• testing: test/RF11, RF26, RF30, RNF09, RNF30 - testing de ciclo de vida de tareas**- #115**<br>• test/RNF02,RNF03,RNF19,RNF20,RNF31,RNF33: testing de robustez, recuperación e instalación - #62 #71 #75 #76 #79 #80**- #117**<br>Jocelyn<br>• feat: queue-robustness-and-observability \[RF-14, RF-23, RF-24, RF-25, RF-27, RF-28, RNF-08, RNF-21, RNF-22, RNF-23, RNF-27, RNF-29\]**- #116** | 18 de octubre #110 20 de octubre #111 24 de octubre #115 30 de octubre #116 30 de octubre #117 |
| 3 | Avance 3.1 Servicio de red y cliente remoto #14 | Denice | feat: implementacion servicio de red cliente remoto \[RF-18, RF-19, RF-22, RNF-15, RNF-26, RNF-25, RNF-05\]**- #135** |  |
| 3 | Avance 3.2 Protocolo de comunicación #15 | Benjamín | Benjamin dev** #133** | 20 de Noviembre #133 |
| 3 | Avance 3.3 Desconexiones y múltiples clientes #16 | Denice | feat: implementacion servicio de red cliente remoto \[RF-18, RF-19, RF-22, RNF-15, RNF-26, RNF-25, RNF-05\]**- #135** |  |
| 3 | Avance 3.4 Seguridad y acceso remoto #17 | Benjamín Denice | Benjamin<br>• Benjamin dev** #133**<br>Denice<br>• feat: implementacion servicio de red cliente remoto \[RF-18, RF-19, RF-22, RNF-15, RNF-26, RNF-25, RNF-05\]**- #135** | 20 de Noviembre #133 |
| 3 | Avance 3.5 Verificación final #20 | Denice Jocelyn | feat: implementacion servicio de red cliente remoto \[RF-18, RF-19, RF-22, RNF-15, RNF-26, RNF-25, RNF-05\]**- #135**  |  |
| 3 | Avance 3.6: Entregables Finales y Documentación #120 | Benjamín Jocelyn Alexia | Benjamin dev**- #133**  | 20 de Noviembre #133 |

## 9. Gestión de riesgos e incidentes

Cada riesgo o incidente que afectó el proyecto queda registrado con su mitigación.&#32;

### Registro de riesgos

| Riesgo | Probabilidad | Impacto | Mitigación | Resultado |
| --- | --- | --- | --- | --- |
| R-01: Retrasos en implementación de red y cliente remoto | Media | Alto | Dividir tareas, reutilizar núcleo y activar red solo con `--listen-host` | Mitigado en base funcional |
| R-02: Acceso no autorizado o vulnerabilidades en red | Media | Alto | Bloquear `0.0.0.0`/no-privadas, exigir `--allow-cidr`, validar IP y apagar red por defecto | Parcial (sin TLS/mTLS ni autenticación) |
| R-03: Fallos de protocolo, fragmentación, desconexiones o multi-cliente | Media | Alto | Cabecera de 4 bytes + JSON, `MessageReader` con timeouts/límites, cupos y manejo de desconexiones | Mitigado |
| R-04: Regresiones en cola, estados, concurrencia, cancelación o duplicados | Media | Alto | Núcleo y scheduler FIFO acotado únicos, validación de entradas/IDs y bloqueo de cancelaciones repetidas | Mitigado en código base |
| R-05 : Pérdida/inconsistencia de historial, salidas o recuperación tras reinicio/falla | Baja | Alto | SQLite durable (`DELETE`/`EXTRA`), `daemon.lock`, `fail-closed` y recuperación conservadora con `/proc` | Mitigado |
| R-06: Fuga de procesos, archivos, sockets o caída inesperada de hijos al cerrar | Media | Alto | Grupos de procesos con `SIGTERM`->`SIGKILL`, cierre ordenado de red/gestor y limpieza de socket propio | Mitigado en cierre |
| R-07: Documentación, trazabilidad, responsabilidades o QA incompletos | Media | Medio | Gestionar entregables del Avance 3.6 y revisar avances/pruebas | En cierre final |
| R-08: Fallos de instalación/reproducibilidad o retrasos del MVP local | Baja | Alto | Mantener flujo local por socket Unix y empaquetado de comandos | Mitigado en MVP local |
| R-09: Defectos en verificación cruzada/demo o pruebas tardías/insuficientes | Media | Alto | Errores estructurados, sanitización de logs (`0700`/`0600`) y ejecución de pruebas | En validación final |
| R-10: Dificultad para explicar/demostrar o documentación desactualizada | Media | Alto | Documentar protocolo, configuración y flujo; alinear guías con implementación real | En validación final |

### Registro de incidentes

| Fecha | Avance | Descripción | Causa | Solución | Responsable | Referencia |
| --- | --- | --- | --- | --- | --- | --- |
| 27 de octubre de 2026 | 2 | Pérdida de correlación de `ReqID` en eventos posteriores al registro inicial de una solicitud IPC (`TC-119` inicial `FAIL`), impidiendo seguir todo el flujo por `ReqID` (afectando RNF-22). | El `ReqID` se asociaba principalmente a la recepción de la solicitud IPC, pero no se propagaba ni mantenía de forma consistente en los eventos posteriores de procesamiento/logging. | Se corrigió la propagación y uso del `ReqID` en el flujo de logging y se revalidó el bloque `TC-114` a `TC-120` (`7 PASS / 0 FAIL`). | Equipo de desarrollo (fix) / QA (detección en `TC-119` y revalidación) | `INC-001`, RNF-22, `TC-119` (`TC-114`–`TC-120`), PR #116, commit `a5f22f6`, `EV-020` / `EV-021` |

## 10. Control de cambios

La migración a la arquitectura de red se gestionó con un Change Request formal (#125), que el Arquitecto redacta con su análisis de impacto. Aquí se resume cada cambio relevante del proyecto.

| ID | Fecha | Avance | Cambio solicitado | Motivo | Impacto (alcance, tiempo, riesgo) | Decisión |
| --- | --- | --- | --- | --- | --- | --- |
| CR-01 | 16 de noviembre de 2026 | 3 | Migración de operación local a arquitectura de red | Requisitos RF-18 y RF-19 (operación remota con misma semántica local/remota, protocolo v1, seguridad LAN/VPN y concurrencia de clientes) | **Alcance:** Añade transporte remoto opcional (TCP/TLS/mTLS y redes/CIDR) sobre el núcleo existente sin reemplazar Unix IPC; sin clúster ni reejecución de historial. **Tiempo:** Pendiente de implementación, pruebas y certificación; sin fechas nuevas asignadas en el documento. **Riesgo:** Alto/Crítico (exposición pública o acceso no autorizado, fugas en bitácoras, desconexiones/cierre con SQLite o workers activos, saturación de clientes lentos y latencia RNF-05). | Cumple con lo básico y funcional ( cliente `--host`/`--port`, todas las operaciones, protocolo v1, fragmentación, desconexiones, concurrencia con límites y cierre controlado), pero deja 3 aspectos en nivel básico/parcial: bloqueo por `--allow-cidr` y topes por IP sin TLS/mTLS ni autenticación de identidad (dependiendo de la confianza de LAN/VPN) y validación de redes privadas/loopback/link-local sin perfiles explícitos (`local`, `lan`, `vpn`). Adecuado si se evalúa operación funcional en red privada/VPN confiable. |

