# Módulo 9 · Catálogo de exámenes

**Equipo 6** · Luis Fernando Guerrero Pedroza · Tendzin Angello Diaz Estrada · Erick Daniel Rosales González · Gabriell Quetzalli Santana Reyes

## Resumen y alcance

El Coordinador académico registra tipos de examen, define los requisitos y decide cuándo modificarlos, desactivarlos o reactivarlos. El Calendario de exámenes consulta tipos para programar evaluaciones. Registro de calificaciones usa los requisitos aplicables para evaluar un resultado.

El Catálogo define categorías y requisitos. El Calendario administra fechas, Profesor con función de aplicador y espacio o Modalidad virtual.

## Actores y permisos

| Actor | A quién representa | Qué puede hacer |
|---|---|---|
| Coordinador académico | Responsable académico de los tipos y requisitos de evaluación. | Administrar tipos de examen y requisitos. |
| Profesor | Persona que imparte una Materia al grupo asignado. | Consultar tipos activos y requisitos. |
| Alumno | Persona inscrita en el grupo que consulta sus propios registros. | Consultar tipos activos y requisitos. |

## Requerimientos funcionales y trazabilidad

| RF | Requerimiento | Casos |
|---|---|---|
| RF-01 | Registrar tipos con clave única, incluso frente a tipos inactivos. | CU-01, CU-04 |
| RF-02 | Guardar y validar asistencia mínima, calificación aprobatoria y oportunidades. | CU-01, CU-02 |
| RF-03 | Modificar requisitos o desactivar tipos cuando el Calendario confirme que no hay exámenes pendientes. | CU-02 |
| RF-04 | Consultar los tipos activos y sus requisitos. | CU-03 |
| RF-05 | Reactivar un tipo inactivo con su misma clave, conservando el historial. | CU-05 |

## Casos de uso

Las asociaciones indican quién inicia cada operación. Una relación de inclusión identifica una operación obligatoria invocada desde el caso principal.

![Casos de uso de Catálogo de exámenes](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dcu.png)

[Fuente editable · Casos de uso de Catálogo de exámenes](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dcu.wsd)

| ID | Operación | Actor o invocación | Condición de éxito | Resultado |
|---|---|---|---|---|
| CU-01 | Registrar tipo de examen | Coordinador académico | Clave disponible y requisitos válidos | Tipo disponible para programar exámenes |
| CU-02 | Modificar o desactivar tipo de examen | Coordinador académico | Tipo activo, sin exámenes pendientes y datos válidos | Catálogo actualizado con historial |
| CU-03 | Consultar Catálogo de exámenes | Profesor o Alumno | Hay tipos activos | Consulta completada |
| CU-04 | Validar clave única | Incluido por CU-01 | Clave con formato válido y sin coincidencia | CU-01 puede continuar con el registro |
| CU-05 | Reactivar tipo de examen | Coordinador académico | Tipo inactivo y requisitos válidos | Tipo disponible para nuevas programaciones |

## Contexto y componentes


Actores y módulos que intercambian información.

![Nivel 1 · Catálogo de exámenes](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-contexto.png)

[Fuente editable · Nivel 1 · Catálogo de exámenes](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-contexto.wsd)

Distribución de responsabilidades dentro del módulo.

![Nivel 2 · Catálogo de exámenes](../architecture/diagrams/nivel-2-especiales/n2-m9-catalogo-examenes-componentes.png)

[Fuente editable · Nivel 2 · Catálogo de exámenes](../architecture/diagrams/nivel-2-especiales/n2-m9-catalogo-examenes-componentes.wsd)

## Secuencia, actividades y componentes por caso

La secuencia muestra quién envía cada mensaje. La actividad identifica la decisión que permite o bloquea la operación. Los componentes indican quién recibe la petición, qué consulta y dónde se conserva el resultado.

### CU-01 · Registrar tipo de examen

**Inicio.** Captura clave, nombre y requisitos. **Condición.** Clave disponible y requisitos válidos. **Resultado.** Tipo disponible para programar exámenes. Si la condición falla, el sistema debe indicar clave duplicada o requisito inválido.

![Secuencia · CU-01](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dse-cu01.png)

[Fuente editable · Secuencia · CU-01](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dse-cu01.wsd)

![Actividades · CU-01](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dac-cu01.png)

[Fuente editable · Actividades · CU-01](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dac-cu01.wsd)

![Componentes · CU-01](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dco-cu01.png)

[Fuente editable · Componentes · CU-01](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dco-cu01.wsd)

### CU-02 · Modificar o desactivar tipo de examen

**Inicio.** Selecciona tipo y solicita editar requisitos o desactivarlo. **Condición.** Tipo activo, sin exámenes pendientes y datos válidos. **Resultado.** Catálogo actualizado con historial. Si la condición falla, el sistema debe bloquear el cambio y explicar la causa.

![Secuencia · CU-02](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dse-cu02.png)

[Fuente editable · Secuencia · CU-02](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dse-cu02.wsd)

![Actividades · CU-02](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dac-cu02.png)

[Fuente editable · Actividades · CU-02](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dac-cu02.wsd)

![Componentes · CU-02](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dco-cu02.png)

[Fuente editable · Componentes · CU-02](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dco-cu02.wsd)

### CU-03 · Consultar Catálogo de exámenes

**Inicio.** Solicita los tipos activos y sus requisitos. **Condición.** Hay tipos activos. **Resultado.** Consulta completada. Si la condición falla, el sistema debe mostrar que no hay tipos activos.

![Secuencia · CU-03](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dse-cu03.png)

[Fuente editable · Secuencia · CU-03](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dse-cu03.wsd)

![Actividades · CU-03](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dac-cu03.png)

[Fuente editable · Actividades · CU-03](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dac-cu03.wsd)

![Componentes · CU-03](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dco-cu03.png)

[Fuente editable · Componentes · CU-03](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dco-cu03.wsd)

### CU-04 · Validar clave única

**Inicio.** CU-01 solicita comprobar la clave propuesta. **Condición.** Clave con formato válido y sin coincidencia. **Resultado.** CU-01 puede continuar con el registro. Si la condición falla, el sistema debe devolver clave inválida o duplicada a CU-01.

![Secuencia · CU-04](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dse-cu04.png)

[Fuente editable · Secuencia · CU-04](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dse-cu04.wsd)

![Actividades · CU-04](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dac-cu04.png)

[Fuente editable · Actividades · CU-04](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dac-cu04.wsd)

![Componentes · CU-04](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dco-cu04.png)

[Fuente editable · Componentes · CU-04](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dco-cu04.wsd)

### CU-05 · Reactivar tipo de examen

**Inicio.** Selecciona un tipo inactivo. **Condición.** Tipo inactivo y requisitos válidos. **Resultado.** Tipo disponible para nuevas programaciones. Si la condición falla, el sistema debe informar que la reactivación no procede.

![Secuencia · CU-05](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dse-cu05.png)

[Fuente editable · Secuencia · CU-05](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dse-cu05.wsd)

![Actividades · CU-05](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dac-cu05.png)

[Fuente editable · Actividades · CU-05](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dac-cu05.wsd)

![Componentes · CU-05](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dco-cu05.png)

[Fuente editable · Componentes · CU-05](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-dco-cu05.wsd)

## Estados

### Tipo de examen

El Coordinador académico determina qué tipos pueden utilizarse para nuevas programaciones. Desactivar un tipo conserva su clave y su historial.

![Tipo de examen](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-des-tipo.png)

[Fuente editable · Tipo de examen](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-des-tipo.wsd)

### Disponibilidad de edición de requisitos

Condición derivada del Calendario de exámenes. El primer examen pendiente bloquea la edición y la aplicación o cancelación del último la habilita. Se consulta nuevamente al guardar. Este estado se calcula independientemente del estado activo o inactivo del tipo.

![Disponibilidad de edición de requisitos](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-des-requisitos.png)

[Fuente editable · Disponibilidad de edición de requisitos](../architecture/diagrams/nivel-1-modulos/n1-m9-catalogo-examenes-des-requisitos.wsd)

## Datos, metadatos y reglas


| Campo | Descripción | Tipo | Formato o regla | Obligatorio |
|---|---|---|---|---|
| id_tipo_examen | Identificador interno | Entero | Autonumérico | Sí |
| clave | Clave visible | Texto | 3 a 10 caracteres en mayúsculas (ej. EX-ORD), única | Sí |
| nombre | Nombre del tipo | Texto | Hasta 60 caracteres | Sí |
| descripcion | Para qué sirve | Texto | Hasta 250 caracteres | No |
| asistencia_minima | Asistencia para poder presentar | Decimal | De 0 a 100 % | Sí |
| calificacion_aprobatoria | Mínimo para aprobar | Decimal | De 0 a 10 | Sí |
| oportunidades | Veces que se puede presentar | Entero | 1 o más | Sí |
| estado | Disponibilidad | Texto | Activo o Inactivo | Sí |
| fecha_alta | Cuándo se registró | Fecha | AAAA-MM-DD | Sí |
| registrado_por | Quién lo registró | Entero | Coordinador académico | Sí |

### Tipos iniciales
Claves de referencia que el Calendario de exámenes debe consultar al programar.

| Clave | Nombre |
|---|---|
| EX-PAR | Examen parcial |
| EX-ORD | Examen ordinario |
| EX-EXT | Examen extraordinario |
| EX-TS | Examen a título de suficiencia |


Una clave distingue un tipo durante toda su vida. La edición de requisitos y la desactivación consultan primero si el Calendario de exámenes tiene evaluaciones pendientes de ese tipo. Al editar se conserva la versión utilizada en evaluaciones anteriores. Para nuevas programaciones se ofrecen tipos activos. La consulta histórica conserva el tipo y los requisitos aplicados aunque después se desactive o cambie. La reactivación conserva la misma clave.

## Requerimientos no funcionales y comprobación

| ID | Propiedad | Comprobación |
|---|---|---|
| RNF-01 | Autorización | Una cuenta de consulta no puede modificar requisitos. |
| RNF-02 | Integridad histórica | Desactivar un tipo conserva la clave, los registros pasados y la versión usada. |
| RNF-03 | Consistencia | Calendario y Calificaciones obtienen los mismos requisitos para la misma clave y versión. |

## Glosario

El **tipo de examen** define una categoría y sus requisitos. El **examen programado** es una evaluación concreta del Calendario de exámenes. El **Periodo de exámenes** delimita sus fechas posibles. Una **oportunidad** es una ocasión permitida para presentar la evaluación.

## Modelos compartidos

[Diagrama de clases del sistema](../architecture/diagrams/nivel-0-contexto/n0-sistema-dcl.png) · [Modelo de datos de M6 y M9](../architecture/diagrams/nivel-2-especiales/n2-m6-m9-datos.png) · [Fuente del modelo de datos](../architecture/diagrams/nivel-2-especiales/n2-m6-m9-datos.wsd)
