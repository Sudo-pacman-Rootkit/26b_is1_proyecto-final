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
| RF-01 | Capturar la calificación numérica o NP por alumno inscrito y evaluación. | CU-01 |
| RF-02 | Permitir capturas únicamente dentro de la Ventana de captura. | CU-01, CU-07 |
| RF-03 | Registrar asistencia del grupo y calcular el porcentaje por alumno. | CU-02 |
| RF-04 | Generar y cerrar el acta cuando todos los inscritos tengan resultado. | CU-03, CU-08 |
| RF-05 | Oficializar el acta cerrada y comunicar las acreditaciones a Materias. | CU-04 |
| RF-06 | Permitir al Alumno consultar sus resultados oficiales vigentes. | CU-05 |
| RF-07 | Registrar una Solicitud de revisión sobre un resultado oficial propio. | CU-06 |
| RF-08 | Permitir al Profesor del grupo dictaminar la revisión y comunicar el motivo. | CU-09 |
| RF-09 | Permitir al Profesor presentar una Solicitud de rectificación con la evidencia de la revisión. | CU-10 |
| RF-10 | Permitir al Personal de control escolar autorizar y registrar la corrección o rechazarla conservando su motivo. | CU-11 |

## Casos de uso

Las asociaciones indican quién inicia cada operación. Una relación de inclusión identifica una operación obligatoria invocada desde el caso principal.

![Casos de uso de Registro de calificaciones](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dcu.png)

[Fuente editable · Casos de uso de Registro de calificaciones](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dcu.wsd)

| ID | Operación | Actor o invocación | Condición de éxito | Resultado |
|---|---|---|---|---|
| CU-01 | Capturar calificaciones | Profesor | Inscrito, acta en captura, ventana abierta y valor válido | Captura confirmada |
| CU-02 | Registrar asistencia | Profesor | Grupo asignado y fecha dentro del Periodo escolar | Asistencia actualizada |
| CU-03 | Cerrar acta | Profesor | Acta en captura y todos tienen calificación o NP | Acta cerrada, disponible para oficializar |
| CU-04 | Oficializar acta | Personal de control escolar | Acta cerrada y usuario autorizado | Resultados oficiales disponibles |
| CU-05 | Consultar calificaciones | Alumno | Hay resultados oficiales para el alumno y periodo | Consulta de resultados propios |
| CU-06 | Presentar Solicitud de revisión | Alumno | Calificación propia y oficializada | Folio de revisión disponible |
| CU-07 | Validar Ventana de captura | Incluido por CU-01 | Fecha de captura dentro del intervalo autorizado | CU-01 puede continuar |
| CU-08 | Generar acta | Incluido por CU-03 | Lista inscrita completa con resultado o NP | Detalle listo para cerrar en CU-03 |
| CU-09 | Atender Solicitud de revisión | Profesor | Revisión pendiente del grupo asignado | Respuesta al Alumno y decisión registrada |
| CU-10 | Presentar Solicitud de rectificación | Profesor | Dictamen favorable y sin rectificación pendiente para esa revisión | Solicitud de rectificación pendiente |
| CU-11 | Resolver Solicitud de rectificación | Personal de control escolar | Solicitud pendiente y usuario autorizado | Alumno y Profesor pueden conocer el dictamen |

## Contexto y componentes


Actores y módulos que intercambian información.

![Nivel 1 · Registro de calificaciones](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-contexto.png)

[Fuente editable · Nivel 1 · Registro de calificaciones](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-contexto.wsd)

Distribución de responsabilidades dentro del módulo.

![Nivel 2 · Registro de calificaciones](../architecture/diagrams/nivel-2-especiales/n2-m6-calificaciones-componentes.png)

[Fuente editable · Nivel 2 · Registro de calificaciones](../architecture/diagrams/nivel-2-especiales/n2-m6-calificaciones-componentes.wsd)

## Secuencia, actividades y componentes por caso

La secuencia muestra quién envía cada mensaje. La actividad identifica la decisión que permite o bloquea la operación. Los componentes indican quién recibe la petición, qué consulta y dónde se conserva el resultado.

### CU-01 · Capturar calificaciones

Para evaluación final, la captura también comprueba asistencia mínima y oportunidades con la versión de requisitos del acta. Si falla, conserva el resultado previo.

**Inicio.** Selecciona grupo y evaluación e indica calificación o NP. **Condición.** Inscrito, acta en captura, ventana abierta y valor válido. **Resultado.** Captura confirmada. Si la condición falla, el sistema debe rechazar la captura e indicar la condición incumplida.

![Secuencia · CU-01](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu01.png)

[Fuente editable · Secuencia · CU-01](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu01.wsd)

![Actividades · CU-01](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu01.png)

[Fuente editable · Actividades · CU-01](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu01.wsd)

![Componentes · CU-01](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu01.png)

[Fuente editable · Componentes · CU-01](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu01.wsd)

### CU-02 · Registrar asistencia

**Inicio.** Selecciona grupo, fecha y alumnos presentes. **Condición.** Grupo asignado y fecha dentro del Periodo escolar. **Resultado.** Asistencia actualizada. Si la condición falla, el sistema debe informar fecha o grupo no válido.

![Secuencia · CU-02](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu02.png)

[Fuente editable · Secuencia · CU-02](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu02.wsd)

![Actividades · CU-02](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu02.png)

[Fuente editable · Actividades · CU-02](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu02.wsd)

![Componentes · CU-02](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu02.png)

[Fuente editable · Componentes · CU-02](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu02.wsd)

### CU-03 · Cerrar acta

**Inicio.** Solicita el cierre del acta de su grupo. **Condición.** Acta en captura y todos tienen calificación o NP. **Resultado.** Acta cerrada, disponible para oficializar. Si la condición falla, el sistema debe indicar resultados faltantes o estado incompatible.

![Secuencia · CU-03](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu03.png)

[Fuente editable · Secuencia · CU-03](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu03.wsd)

![Actividades · CU-03](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu03.png)

[Fuente editable · Actividades · CU-03](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu03.wsd)

![Componentes · CU-03](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu03.png)

[Fuente editable · Componentes · CU-03](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu03.wsd)

### CU-04 · Oficializar acta

**Inicio.** Selecciona el acta cerrada. **Condición.** Acta cerrada y usuario autorizado. **Resultado.** Resultados oficiales disponibles. Si la condición falla, el sistema debe informar que el acta no se puede oficializar.

![Secuencia · CU-04](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu04.png)

[Fuente editable · Secuencia · CU-04](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu04.wsd)

![Actividades · CU-04](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu04.png)

[Fuente editable · Actividades · CU-04](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu04.wsd)

![Componentes · CU-04](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu04.png)

[Fuente editable · Componentes · CU-04](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu04.wsd)

### CU-05 · Consultar calificaciones

**Inicio.** Selecciona un Periodo escolar. **Condición.** Hay resultados oficiales para el alumno y periodo. **Resultado.** Consulta de resultados propios. Si la condición falla, el sistema debe mostrar consulta vacía.

![Secuencia · CU-05](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu05.png)

[Fuente editable · Secuencia · CU-05](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu05.wsd)

![Actividades · CU-05](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu05.png)

[Fuente editable · Actividades · CU-05](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu05.wsd)

![Componentes · CU-05](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu05.png)

[Fuente editable · Componentes · CU-05](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu05.wsd)

### CU-06 · Presentar Solicitud de revisión

**Inicio.** Selecciona una calificación oficial propia y explica el motivo. **Condición.** Calificación propia y oficializada. **Resultado.** Folio de revisión disponible. Si la condición falla, el sistema debe explicar por qué no procede la revisión.

![Secuencia · CU-06](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu06.png)

[Fuente editable · Secuencia · CU-06](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu06.wsd)

![Actividades · CU-06](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu06.png)

[Fuente editable · Actividades · CU-06](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu06.wsd)

![Componentes · CU-06](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu06.png)

[Fuente editable · Componentes · CU-06](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu06.wsd)

### CU-07 · Validar Ventana de captura

**Inicio.** CU-01 solicita validar las fechas del grupo. **Condición.** Fecha de captura dentro del intervalo autorizado. **Resultado.** CU-01 puede continuar. Si la condición falla, el sistema debe devolver captura bloqueada a CU-01.

![Secuencia · CU-07](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu07.png)

[Fuente editable · Secuencia · CU-07](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu07.wsd)

![Actividades · CU-07](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu07.png)

[Fuente editable · Actividades · CU-07](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu07.wsd)

![Componentes · CU-07](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu07.png)

[Fuente editable · Componentes · CU-07](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu07.wsd)

### CU-08 · Generar acta

**Inicio.** CU-03 solicita generar el acta para cierre. **Condición.** Lista inscrita completa con resultado o NP. **Resultado.** Detalle listo para cerrar en CU-03. Si la condición falla, el sistema debe devolver detalle de alumnos pendientes.

![Secuencia · CU-08](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu08.png)

[Fuente editable · Secuencia · CU-08](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu08.wsd)

![Actividades · CU-08](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu08.png)

[Fuente editable · Actividades · CU-08](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu08.wsd)

![Componentes · CU-08](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu08.png)

[Fuente editable · Componentes · CU-08](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu08.wsd)

### CU-09 · Atender Solicitud de revisión

**Inicio.** Abre la solicitud de un alumno de su grupo. **Condición.** Revisión pendiente del grupo asignado. **Resultado.** Respuesta al Alumno y decisión registrada. Si la condición falla, el sistema debe denegar atención e indicar motivo.

![Secuencia · CU-09](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu09.png)

[Fuente editable · Secuencia · CU-09](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu09.wsd)

![Actividades · CU-09](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu09.png)

[Fuente editable · Actividades · CU-09](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu09.wsd)

![Componentes · CU-09](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu09.png)

[Fuente editable · Componentes · CU-09](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu09.wsd)

### CU-10 · Presentar Solicitud de rectificación

**Inicio.** Envía la corrección justificada y referencia la revisión. **Condición.** Dictamen favorable y sin rectificación pendiente para esa revisión. **Resultado.** Solicitud de rectificación pendiente. Si la condición falla, el sistema debe devolver motivo y conservar resultado.

![Secuencia · CU-10](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu10.png)

[Fuente editable · Secuencia · CU-10](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu10.wsd)

![Actividades · CU-10](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu10.png)

[Fuente editable · Actividades · CU-10](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu10.wsd)

![Componentes · CU-10](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu10.png)

[Fuente editable · Componentes · CU-10](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu10.wsd)

### CU-11 · Resolver Solicitud de rectificación

**Inicio.** Examina la solicitud, la evidencia y el resultado vigente. **Condición.** Solicitud pendiente y usuario autorizado. **Resultado.** Alumno y Profesor pueden conocer el dictamen. Si la condición falla, el sistema debe informar operación no disponible.

![Secuencia · CU-11](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu11.png)

[Fuente editable · Secuencia · CU-11](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu11.wsd)

![Actividades · CU-11](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu11.png)

[Fuente editable · Actividades · CU-11](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dac-cu11.wsd)

![Componentes · CU-11](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu11.png)

[Fuente editable · Componentes · CU-11](../architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dco-cu11.wsd)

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

**Calificación.** Resultado que obtiene un alumno en una evaluación de su grupo, expresado como valor numérico o NP.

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
| RNF-01 | Acceso por sesión, rol y grupo | Verificar que la captura y la oficialización requieran sesión y permisos. Una cuenta de Alumno solo puede consultar sus propios resultados. |
| RNF-02 | Integridad de la lista de inscritos | Verificar que solo se capture para inscritos. Un cierre incompleto deja el acta en captura y señala los registros pendientes. |
| RNF-03 | Legibilidad de la consulta de calificaciones | Verificar que el Alumno pueda distinguir materia, periodo y resultado oficial. |
| RNF-04 | Trazabilidad de las rectificaciones | A partir de una corrección se recuperan el valor previo, el nuevo, el motivo y el responsable. |

## Glosario

**NP** significa «No presentó». **Oficializar** es registrar como oficial un acta cerrada mediante la validación de Control Escolar. **Ventana de captura** es el intervalo del Periodo escolar habilitado para registrar calificaciones. La **Solicitud de revisión** inicia con el Alumno. La **Solicitud de rectificación** inicia con el Profesor cuando su dictamen justifica corregir el resultado.

## Modelos compartidos

[Diagrama de clases del sistema](../architecture/diagrams/nivel-0-contexto/n0-sistema-dcl.png) · [Fuente del diagrama de clases](../architecture/diagrams/nivel-0-contexto/n0-sistema-dcl.wsd) · [Modelo de datos de M6 y M9](../architecture/diagrams/nivel-2-especiales/n2-m6-m9-datos.png) · [Fuente del modelo de datos](../architecture/diagrams/nivel-2-especiales/n2-m6-m9-datos.wsd)

## Relación con otros módulos

- [Periodos escolares](m10-periodos-escolares.md) proporciona las fechas de captura.
- [Inscripciones](m2-inscripciones.md) proporciona la lista de inscritos por grupo.
- [Catálogo de exámenes](m9-catalogo-examenes.md) proporciona los requisitos por tipo de examen.
- [Asignaturas](m4-asignaturas.md) recibe las acreditaciones de los alumnos.
- [Alumnos](m1-alumnos.md) muestra las calificaciones que guarda este módulo.
