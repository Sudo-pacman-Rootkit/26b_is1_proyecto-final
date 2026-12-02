# Módulo 6 · Registro de calificaciones

**Equipo 6** · Luis Fernando Guerrero Pedroza · Tendzin Angello Diaz Estrada · Erick Daniel Rosales González · Gabriell Quetzalli Santana Reyes

## Resumen y alcance

El Profesor registra asistencia y resultados del grupo, cierra el acta y atiende las revisiones del Alumno. El Personal de control escolar oficializa el acta y resuelve las rectificaciones. El módulo consulta la lista de inscritos, la Ventana de captura y los requisitos del tipo de examen.

Las fechas de exámenes y la asignación de espacios corresponden al Calendario de exámenes y a Aulas.

## Actores y permisos

| Actor | A quién representa | Qué puede hacer |
|---|---|---|
| Profesor | Persona que imparte una Materia al grupo asignado. | Capturar y cerrar para su grupo, atender revisiones y solicitar rectificación. |
| Alumno | Persona inscrita en el grupo que consulta sus propios registros. | Consultar sus resultados y presentar una Solicitud de revisión. |
| Personal de control escolar | Personal institucional que valida y registra actos académicos oficiales. | Oficializar el acta cerrada y autorizar o rechazar y registrar una rectificación. |

## Requerimientos funcionales y trazabilidad

| RF | Requerimiento | Casos |
|---|---|---|
| RF-01 | Capturar la calificación numérica o NP por alumno inscrito y evaluación. | UC01 |
| RF-02 | Permitir capturas únicamente dentro de la Ventana de captura. | UC01, UC07 |
| RF-03 | Registrar asistencia del grupo y calcular el porcentaje por alumno. | UC02 |
| RF-04 | Generar y cerrar el acta cuando todos los inscritos tengan resultado. | UC03, UC08 |
| RF-05 | Oficializar el acta cerrada y comunicar las acreditaciones a Materias. | UC04 |
| RF-06 | Permitir al Alumno consultar sus resultados oficiales vigentes. | UC05 |
| RF-07 | Registrar una Solicitud de revisión sobre un resultado oficial propio. | UC06 |
| RF-08 | Permitir al Profesor del grupo dictaminar la revisión y comunicar el motivo. | UC09 |
| RF-09 | Permitir al Profesor presentar una Solicitud de rectificación con la evidencia de la revisión. | UC10 |
| RF-10 | Permitir al Personal de control escolar autorizar y registrar la corrección o rechazarla conservando su motivo. | UC11 |

## Casos de uso

Las asociaciones indican quién inicia cada operación. Una relación de inclusión identifica una operación obligatoria invocada desde el caso principal.

![Casos de uso de Registro de calificaciones](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dcu.png)

[Fuente editable · Casos de uso de Registro de calificaciones](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dcu.wsd)

| ID | Operación | Actor o invocación | Condición de éxito | Resultado |
|---|---|---|---|---|
| UC01 | Capturar calificaciones | Profesor | Inscrito, acta en captura, ventana abierta y valor válido | Captura confirmada |
| UC02 | Registrar asistencia | Profesor | Grupo asignado y fecha dentro del Periodo escolar | Asistencia actualizada |
| UC03 | Cerrar acta | Profesor | Acta en captura y todos tienen calificación o NP | Acta cerrada, disponible para oficializar |
| UC04 | Oficializar acta | Personal de control escolar | Acta cerrada y usuario autorizado | Resultados oficiales disponibles |
| UC05 | Consultar calificaciones | Alumno | Hay resultados oficiales para el alumno y periodo | Consulta de resultados propios |
| UC06 | Presentar Solicitud de revisión | Alumno | Calificación propia y oficializada | Folio de revisión disponible |
| UC07 | Validar Ventana de captura | Incluido por UC01 | Fecha de captura dentro del intervalo autorizado | UC01 puede continuar |
| UC08 | Generar acta | Incluido por UC03 | Lista inscrita completa con resultado o NP | Detalle listo para cerrar en UC03 |
| UC09 | Atender Solicitud de revisión | Profesor | Revisión pendiente del grupo asignado | Respuesta al Alumno y decisión registrada |
| UC10 | Presentar Solicitud de rectificación | Profesor | Dictamen favorable y sin rectificación pendiente para esa revisión | Solicitud de rectificación pendiente |
| UC11 | Resolver Solicitud de rectificación | Personal de control escolar | Solicitud pendiente y usuario autorizado | Alumno y Profesor pueden conocer el dictamen |

## Contexto y componentes


Actores y módulos que intercambian información.

![Nivel 1 · Registro de calificaciones](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-contexto.png)

[Fuente editable · Nivel 1 · Registro de calificaciones](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-contexto.wsd)

Distribución de responsabilidades dentro del módulo.

![Nivel 2 · Registro de calificaciones](../architecture/diagrams/nivel-2-especiales/n2-m6-calificaciones-componentes.png)

[Fuente editable · Nivel 2 · Registro de calificaciones](../architecture/diagrams/nivel-2-especiales/n2-m6-calificaciones-componentes.wsd)

## Secuencia, actividades y componentes por caso

La secuencia muestra quién envía cada mensaje. La actividad identifica la decisión que permite o bloquea la operación. Los componentes indican quién recibe la petición, qué consulta y dónde se conserva el resultado.

### UC01 · Capturar calificaciones

Para evaluación final, la captura también comprueba asistencia mínima y oportunidades con la versión de requisitos del acta. Si falla, conserva el resultado previo.

**Inicio.** Selecciona grupo y evaluación e indica calificación o NP. **Condición.** Inscrito, acta en captura, ventana abierta y valor válido. **Resultado.** Captura confirmada. Si la condición falla, el sistema debe rechazar la captura e indicar la condición incumplida.

![Secuencia · UC01](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu01.png)

[Fuente editable · Secuencia · UC01](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu01.wsd)

![Actividades · UC01](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu01.png)

[Fuente editable · Actividades · UC01](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu01.wsd)

![Componentes · UC01](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu01.png)

[Fuente editable · Componentes · UC01](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu01.wsd)

### UC02 · Registrar asistencia

**Inicio.** Selecciona grupo, fecha y alumnos presentes. **Condición.** Grupo asignado y fecha dentro del Periodo escolar. **Resultado.** Asistencia actualizada. Si la condición falla, el sistema debe informar fecha o grupo no válido.

![Secuencia · UC02](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu02.png)

[Fuente editable · Secuencia · UC02](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu02.wsd)

![Actividades · UC02](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu02.png)

[Fuente editable · Actividades · UC02](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu02.wsd)

![Componentes · UC02](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu02.png)

[Fuente editable · Componentes · UC02](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu02.wsd)

### UC03 · Cerrar acta

**Inicio.** Solicita el cierre del acta de su grupo. **Condición.** Acta en captura y todos tienen calificación o NP. **Resultado.** Acta cerrada, disponible para oficializar. Si la condición falla, el sistema debe indicar resultados faltantes o estado incompatible.

![Secuencia · UC03](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu03.png)

[Fuente editable · Secuencia · UC03](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu03.wsd)

![Actividades · UC03](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu03.png)

[Fuente editable · Actividades · UC03](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu03.wsd)

![Componentes · UC03](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu03.png)

[Fuente editable · Componentes · UC03](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu03.wsd)

### UC04 · Oficializar acta

**Inicio.** Selecciona el acta cerrada. **Condición.** Acta cerrada y usuario autorizado. **Resultado.** Resultados oficiales disponibles. Si la condición falla, el sistema debe informar que el acta no se puede oficializar.

![Secuencia · UC04](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu04.png)

[Fuente editable · Secuencia · UC04](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu04.wsd)

![Actividades · UC04](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu04.png)

[Fuente editable · Actividades · UC04](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu04.wsd)

![Componentes · UC04](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu04.png)

[Fuente editable · Componentes · UC04](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu04.wsd)

### UC05 · Consultar calificaciones

**Inicio.** Selecciona un Periodo escolar. **Condición.** Hay resultados oficiales para el alumno y periodo. **Resultado.** Consulta de resultados propios. Si la condición falla, el sistema debe mostrar consulta vacía.

![Secuencia · UC05](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu05.png)

[Fuente editable · Secuencia · UC05](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu05.wsd)

![Actividades · UC05](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu05.png)

[Fuente editable · Actividades · UC05](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu05.wsd)

![Componentes · UC05](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu05.png)

[Fuente editable · Componentes · UC05](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu05.wsd)

### UC06 · Presentar Solicitud de revisión

**Inicio.** Selecciona una calificación oficial propia y explica el motivo. **Condición.** Calificación propia y oficializada. **Resultado.** Folio de revisión disponible. Si la condición falla, el sistema debe explicar por qué no procede la revisión.

![Secuencia · UC06](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu06.png)

[Fuente editable · Secuencia · UC06](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu06.wsd)

![Actividades · UC06](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu06.png)

[Fuente editable · Actividades · UC06](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu06.wsd)

![Componentes · UC06](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu06.png)

[Fuente editable · Componentes · UC06](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu06.wsd)

### UC07 · Validar Ventana de captura

**Inicio.** UC01 solicita validar las fechas del grupo. **Condición.** Fecha de captura dentro del intervalo autorizado. **Resultado.** UC01 puede continuar. Si la condición falla, el sistema debe devolver captura bloqueada a UC01.

![Secuencia · UC07](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu07.png)

[Fuente editable · Secuencia · UC07](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu07.wsd)

![Actividades · UC07](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu07.png)

[Fuente editable · Actividades · UC07](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu07.wsd)

![Componentes · UC07](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu07.png)

[Fuente editable · Componentes · UC07](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu07.wsd)

### UC08 · Generar acta

**Inicio.** UC03 solicita generar el acta para cierre. **Condición.** Lista inscrita completa con resultado o NP. **Resultado.** Detalle listo para cerrar en UC03. Si la condición falla, el sistema debe devolver detalle de alumnos pendientes.

![Secuencia · UC08](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu08.png)

[Fuente editable · Secuencia · UC08](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu08.wsd)

![Actividades · UC08](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu08.png)

[Fuente editable · Actividades · UC08](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu08.wsd)

![Componentes · UC08](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu08.png)

[Fuente editable · Componentes · UC08](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu08.wsd)

### UC09 · Atender Solicitud de revisión

**Inicio.** Abre la solicitud de un alumno de su grupo. **Condición.** Revisión pendiente del grupo asignado. **Resultado.** Respuesta al Alumno y decisión registrada. Si la condición falla, el sistema debe denegar atención e indicar motivo.

![Secuencia · UC09](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu09.png)

[Fuente editable · Secuencia · UC09](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu09.wsd)

![Actividades · UC09](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu09.png)

[Fuente editable · Actividades · UC09](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu09.wsd)

![Componentes · UC09](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu09.png)

[Fuente editable · Componentes · UC09](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu09.wsd)

### UC10 · Presentar Solicitud de rectificación

**Inicio.** Envía la corrección justificada y referencia la revisión. **Condición.** Dictamen favorable y sin rectificación pendiente para esa revisión. **Resultado.** Solicitud de rectificación pendiente. Si la condición falla, el sistema debe devolver motivo y conservar resultado.

![Secuencia · UC10](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu10.png)

[Fuente editable · Secuencia · UC10](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu10.wsd)

![Actividades · UC10](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu10.png)

[Fuente editable · Actividades · UC10](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu10.wsd)

![Componentes · UC10](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu10.png)

[Fuente editable · Componentes · UC10](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu10.wsd)

### UC11 · Resolver Solicitud de rectificación

**Inicio.** Examina la solicitud, la evidencia y el resultado vigente. **Condición.** Solicitud pendiente y usuario autorizado. **Resultado.** Alumno y Profesor pueden conocer el dictamen. Si la condición falla, el sistema debe informar operación no disponible.

![Secuencia · UC11](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu11.png)

[Fuente editable · Secuencia · UC11](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu11.wsd)

![Actividades · UC11](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu11.png)

[Fuente editable · Actividades · UC11](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu11.wsd)

![Componentes · UC11](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu11.png)

[Fuente editable · Componentes · UC11](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu11.wsd)

## Estados

### Acta

El Profesor captura y cierra el acta. El Personal de control escolar la oficializa. Una rectificación posterior añade un asiento al historial y conserva el acta oficial.

![Acta](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-des-acta.png)

[Fuente editable · Acta](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-des-acta.wsd)

### Solicitud de revisión

El Alumno inicia la revisión de una calificación oficial. El Profesor puede confirmar el resultado o justificar una rectificación. El dictamen de revisión por sí solo conserva el valor oficial.

![Solicitud de revisión](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-des-revision.png)

[Fuente editable · Solicitud de revisión](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-des-revision.wsd)

### Solicitud de rectificación

Una solicitud del Profesor queda pendiente hasta la resolución del Personal de control escolar. Solo la autorización genera un asiento con el nuevo valor.

![Solicitud de rectificación](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-des-rectificacion.png)

[Fuente editable · Solicitud de rectificación](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-des-rectificacion.wsd)

## Datos, metadatos y reglas


| Campo | Descripción | Tipo | Formato o regla | Obligatorio |
|---|---|---|---|---|
| id_calificacion | Identificador interno | Entero | Autonumérico | Sí |
| id_acta | Acta a la que pertenece | Entero | — | Sí |
| id_alumno | Alumno calificado | Entero | — | Sí |
| evaluacion (derivado del acta) | Parcial, ordinario, extraordinario o título | Texto | Clave del Catálogo (ej. EX-ORD) | Sí |
| valor | Calificación | Decimal | De 0 a 10, hasta dos decimales | Si no es NP |
| es_np | No se presentó | Sí / No | — | Sí |
| porcentaje_asistencia (calculado) | Asistencia del alumno | Decimal | De 0 a 100 | Sí |
| estado (derivado del acta) | Situación | Texto | En captura, Cerrada u Oficializada (igual que su acta) | Sí |
| fecha_captura | Cuándo se capturó | Fecha | AAAA-MM-DD | Sí |
| observaciones | Comentario del profesor | Texto | Hasta 250 caracteres | No |


El acta identifica grupo, Profesor responsable, Periodo escolar y evaluación. El tipo de examen pertenece al acta y cada calificación identifica al Alumno inscrito. La asistencia se registra por grupo, Alumno y fecha. NP significa «No presentó», deja vacío el valor numérico y cuenta como no acreditada.

Solo se captura en la Ventana de captura y con el acta en captura. Para la evaluación final se consultan los requisitos del Catálogo de exámenes. Al cerrar, cada inscrito tiene un resultado. El registro original del acta oficializada se conserva. El resultado vigente incorpora la última rectificación autorizada. Cada rectificación identifica la revisión, valor anterior y propuesto (incluido NP), motivo, Profesor solicitante, responsable de resolución, fecha y decisión. Un rechazo conserva el resultado vigente.

## Requerimientos no funcionales y comprobación

| ID | Propiedad | Comprobación |
|---|---|---|
| RNF-01 | Control de acceso por rol y grupo | Con otra cuenta de Alumno, la consulta no revela resultados ajenos. |
| RNF-02 | Integridad | Un cierre incompleto deja el acta en captura y señala al menos el registro pendiente. |
| RNF-03 | Trazabilidad | A partir de una corrección se recuperan el valor previo, el nuevo, el motivo y el responsable. |

## Glosario

**Ventana de captura** es el intervalo del Periodo escolar habilitado para registrar calificaciones. La **Solicitud de revisión** inicia con el Alumno. La **Solicitud de rectificación** inicia con el Profesor cuando su dictamen justifica corregir el resultado.

## Modelos compartidos

[Diagrama de clases del sistema](../architecture/diagrams/nivel-0-contexto/n0-sistema-dcl.png) · [Modelo de datos de M6 y M9](../architecture/diagrams/nivel-2-especiales/n2-m6-m9-datos.png) · [Fuente del modelo de datos](../architecture/diagrams/nivel-2-especiales/n2-m6-m9-datos.wsd)
