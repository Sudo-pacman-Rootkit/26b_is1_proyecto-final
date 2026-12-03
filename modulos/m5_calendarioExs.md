# MÓDULO CALENDARIO DE EXÁMENES

>
> Equipo 5
> (Jorge Uriel Vidal Morales, Melany Joana Toledo Escamilla, Alan Daniel Salas Gutierrez, Samuel Riveroll Vargas)
>

## Índice

1. [Resumen](#1-resumen)
2. [Objetivo y alcance](#2-objetivo-y-alcance)
3. [Requerimientos funcionales](#3-requerimientos-funcionales)
4. [Actores y tabla de permisos](#4-actores-y-tabla-de-permisos)
5. [Diagramas de contexto](#5-diagramas-de-contexto)
6. [Diagrama de casos de uso](#6-diagrama-de-casos-de-uso)
7. [Diagramas de actividades](#7-diagramas-de-actividades)
8. [Diagramas de secuencia](#8-diagramas-de-secuencia)
9. [Diagramas de componentes](#9-diagramas-de-componentes)
10. [Diagrama de clases](#10-diagrama-de-clases)
11. [Diagramas de estados](#11-diagramas-de-estados)
12. [Modelo entidad-relación](#12-modelo-entidad-relación)
13. [Datos, metadatos y reglas](#13-datos-metadatos-y-reglas)
14. [Relación con otros módulos](#14-relación-con-otros-módulos)
15. [Coherencia del diseño](#15-coherencia-del-diseño)
16. [Glosario y abreviaturas](#16-glosario-y-abreviaturas)
17. [Requerimientos no funcionales](#17-requerimientos-no-funcionales)


## 1. Resumen
El **Módulo de Calendario de Exámenes** es la base para la planificación, organización y publicación de las evaluaciones académicas dentro del sistema de control escolar universitario. Su objetivo principal es automatizar y gestionar la programación de los diferentes tipos de evaluaciones (parciales, ordinarios, extraordinarios y título de suficiencia), garantizando la disponibilidad de aulas, evitando el traslape de horarios para alumnos y docentes, y facilitando la consulta centralizada en tiempo real.

## 2. Objetivo y alcance
### Objetivo
Automatizar y gestionar la planificación, organización y publicación de las evaluaciones académicas, asegurando la disponibilidad de espacios y evitando cruces de horarios para la comunidad estudiantil y docente.

### Alcance
Comprende la definición de periodos de evaluación, asignación de fechas, horarios y aulas, detección automática de conflictos por traslapes, publicación de calendarios y consultas personalizadas para alumnos, profesores y administradores.

### Exclusiones
- No crea periodos escolares ni modifica el catálogo de tipos de exámenes.
- No administra aulas, su capacidad ni las reservas como entidades propias: solicita operaciones al módulo Aulas.
- No realiza inscripciones, asigna calificaciones, registra asistencia efectiva ni acredita materias.
- No incorpora una entidad de historial de cambios: cada examen conserva su registro y su **estado actual**.
- La autenticación y autorización son servicios externos; este módulo utiliza la identidad y los roles obtenidos de ellos.

## 3. Requerimientos funcionales
| ID | Requerimiento | Casos relacionados |
|---|---|---|
| **RF-01** | El Administrador / Coordinador configura ventanas para los tipos de examen de un periodo escolar vigente; puede conservarlas en Borrador, validarlas y habilitarlas conforme a sus reglas. | UC01 |
| **RF-02** | El Administrador / Coordinador registra una evaluación prevista o le asigna fecha, hora inicial/final, asignatura, grupo, aplicador y reserva de aula confirmada. | UC02 |
| **RF-03** | Antes de programar o modificar se validan traslapes de alumnos y profesores y se consulta a Aulas para disponibilidad y aforo; los conflictos impiden confirmar el cambio. | UC03; incluido por UC02 y UC04 |
| **RF-04** | El alumno autenticado consulta exclusivamente exámenes publicados de sus asignaturas y grupos inscritos. | UC07 |
| **RF-05** | El profesor / aplicador autenticado consulta los exámenes publicados que tiene asignados. | UC08 |
| **RF-06** | El Administrador / Coordinador modifica exámenes con nueva validación de conflictos o los cancela, actualizando el estado actual y coordinando la reserva de aula. | UC04, UC05 |
| **RF-07** | El Administrador / Coordinador publica programaciones completas, previamente validadas, para su consulta por usuarios autorizados. | UC06 |
| **RF-08** | El profesor / aplicador consulta la lista de inscritos, y su elegibilidad cuando existan datos suficientes, para exámenes que tiene asignados; no captura asistencia ni calificaciones. | UC09 |

**Trazabilidad:** los nueve casos de uso están cubiertos. RF-06 agrupa dos operaciones diferentes, pero los diagramas UC04 y UC05 se mantienen separados.

## 4. Actores y tabla de permisos
| Actor | Representación y responsabilidades |
|---|---|
| **Administrador / Coordinador** | Usuario autorizado para configurar ventanas, programar, modificar, cancelar y publicar evaluaciones dentro de su ámbito académico. |
| **Alumno** | Estudiante inscrito que consulta únicamente sus evaluaciones publicadas. |
| **Profesor / Aplicador** | Docente responsable que consulta su calendario publicado y las listas correspondientes a sus exámenes. |
| **Sistema (proceso interno)** | Ejecuta UC03 como validación incluida por otros procesos; no es un rol humano. |

### Matriz de permisos por caso de uso

| Caso de uso | Administrador | Alumno | Profesor / Aplicador | Proceso interno |
|---|:---:|:---:|:---:|:---:|
| UC01. Definir ventanas | Sí | No | No | No |
| UC02. Programar examen | Sí | No | No | No |
| UC03. Validar conflictos | Invoca mediante UC02/UC04 | No | No | Sí |
| UC04. Modificar examen | Sí | No | No | No |
| UC05. Cancelar examen | Sí | No | No | No |
| UC06. Publicar calendario | Sí | No | No | No |
| UC07. Consultar agenda del alumno | No | Solo propia | No | No |
| UC08. Consultar agenda del aplicador | No | No | Solo asignada | No |
| UC09. Consultar lista de alumnos | No | No | Solo examen asignado | No |

Las operaciones requieren autenticación y la comprobación del rol y del registro al que se accede. La matriz es específica del Módulo 5; el README general debe contener la matriz de **roles frente a módulos** del sistema completo.


## 5. Diagramas de contexto
![ Diagramas de Contexto (Nivel 0 y Nivel 1) Módulo 5. Calendario de Exámenes](../docs/architecture/diagrams/nivel-0-contexto/n0-m5-sistema-contexto.png)
**Código fuente UML:** [n0-m5-sistema-contexto.wsd](../docs/architecture/diagrams/nivel-0-contexto/n0-m5-sistema-contexto.wsd)


### Descripción
#### Diagrama de Nivel 0 (Contexto)

* **Módulo de Aulas:** Mantiene una comunicación bidireccional solicitando disponibilidad de espacios y devolviendo el catálogo de aulas activas e instaladas.
  
* **Módulo de Inscripciones:** Provee la carga académica de asignaturas y la lista de grupos asociados tanto a alumnos como a docentes.
  
* **Servicio de Autenticación:** Transmite la validación de identidad y el rol activo del usuario para determinar los permisos de operación dentro del sistema.
  
* **Sistema de Control Escolar (Calendario de Exámenes):** Procesa los datos recibidos para programar las evaluaciones y coordinar los recursos.
  
* **Servicio de Notificaciones:** Recibe la emisión de avisos y alertas del calendario para distribuirlos a los usuarios involucrados.
  

#### Diagrama de Nivel 1 (Contenedores / Subsistemas)

* **Actores (Profesor/Aplicador, Administrador/Coordinador, ALUMNOS):** Interfazan con el sistema mediante peticiones seguras (`HTTP/S`) hacia la capa cliente.
  
* **Frontend Web:** Captura las interacciones de los usuarios y distribuye las peticiones mediante llamadas `HTTP/REST` hacia los servicios backend.
  
* **Servicios de Administración:** Gestionan la persistencia de configuraciones, modificaciones de periodos y parámetros.
  
  
* **Servicio de Programación:** Registra los eventos de examen, coordina la validación de espacios y publica eventos hacia la Cola de Mensajes.
  
* **Validador de Conflicto:** Proceso automatizado que interactúa con el Módulo de Aulas para asegurar la disponibilidad sin cruce de horarios.
  
* **Cola de Mensajes & Notificaciones:** Asincroniza la entrega de eventos hacia el Servicio de Notificaciones.


## 6. Diagrama de casos de uso

El diagrama presenta nueve casos de uso del Calendario de Exámenes. El Administrador / Coordinador configura ventanas de evaluación, programa, modifica, cancela y publica. El alumno consulta su calendario personal, mientras que el profesor o aplicador consulta su calendario de exámenes y las listas de asistencia.

![Diagrama de casos de uso del Módulo 5. Calendario de Exámenes](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dcu.png)

**Código fuente UML:** [n1-m5-calendario-dcu.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dcu.wsd)

### Descripción
- **UC1. Definir ventanas de evaluación:** Permite al Administrador / Coordinador establecer y gestionar las fechas habilitadas para cada tipo de examen dentro del periodo escolar vigente; no administra la creación del periodo escolar.
- **UC2. Asignar fecha, horario y aula:** Permite al Administrador / Coordinador programar un examen seleccionando asignatura, grupo, tipo de evaluación, profesor o aplicador, fecha, hora y aula. Incluye la validación de conflictos (UC3).
- **UC3. Validar conflictos de programación (`<<include>>`):** Comprueba traslapes de alumnos y profesores, además de la disponibilidad y el aforo del aula. Se ejecuta desde UC2 y UC4; no requiere un actor humano propio.
- **UC4. Modificar programación de examen:** Permite actualizar una programación existente previa comprobación de permisos, estado y conflictos (UC3), coordinando los cambios de reserva con Aulas y Grupos.
- **UC5. Cancelar programación de examen:** Permite cancelar un examen vigente, conservar su historial y liberar la reserva de espacio asociada. No incluye la validación de traslapes de UC3.
- **UC6. Publicar calendario de exámenes:** Permite al Administrador / Coordinador hacer visibles las programaciones válidas y autorizadas para los usuarios que correspondan.
- **UC7. Consultar calendario personal de exámenes:** Permite al alumno visualizar las evaluaciones publicadas de las asignaturas y grupos en los que está inscrito.
- **UC8. Consultar calendario de aplicación de exámenes:** Permite al profesor o aplicador visualizar los exámenes publicados en los que participa como responsable.
- **UC9. Consultar lista de asistencia:** Permite al profesor o aplicador consultar los alumnos asociados a uno de sus exámenes y su habilitación, cuando la información necesaria esté disponible.


## 7. Diagramas de actividades

Los siguientes diagramas describen el flujo de trabajo y los caminos alternativos de los **nueve casos de uso**. Los actores y los servicios son conceptuales: el proyecto documenta el diseño, no una implementación operativa. Los diagramas de contexto existentes no se modifican.

### UC01. Definir ventanas de evaluación

**Descripción:** El Administrador / Coordinador consulta el periodo escolar y los tipos de examen. Puede guardar la ventana como borrador o validarla; solo una ventana autorizada y dentro del intervalo previsto pasa a habilitada.

![Diagrama de actividades UC01 - Definir ventanas de evaluación](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dac-cu01.png)

**Código fuente UML:** [n1-m5-calendario-dac-cu01.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dac-cu01.wsd)


### UC02. Asignar fecha, horario y aula

**Descripción:** El Administrador / Coordinador selecciona la evaluación, el grupo, el aplicador y el espacio. El sistema utiliza UC03, reserva el aula con el módulo responsable y registra el examen; si falla el registro, se solicita liberar la reserva.

![Diagrama de actividades UC02 - Asignar fecha, horario y aula](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dac-cu02.png)

**Código fuente UML:** [n1-m5-calendario-dac-cu02.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dac-cu02.wsd)


### UC03. Validar conflictos de programación

**Descripción:** Este proceso interno es incluido por UC02 y UC04. Compara exámenes vigentes de alumnos y aplicadores, consulta inscritos y pide a Aulas y Grupos validar disponibilidad y aforo.

![Diagrama de actividades UC03 - Validar conflictos de programación](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dac-cu03.png)

**Código fuente UML:** [n1-m5-calendario-dac-cu03.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dac-cu03.wsd)


### UC04. Modificar programación de examen

**Descripción:** El Administrador / Coordinador consulta el registro actual, propone cambios y vuelve a validar conflictos. La actualización de la reserva y la de la programación se coordinan para evitar inconsistencias.

![Diagrama de actividades UC04 - Modificar programación de examen](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dac-cu04.png)

**Código fuente UML:** [n1-m5-calendario-dac-cu04.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dac-cu04.wsd)


### UC05. Cancelar programación de examen

**Descripción:** El Administrador / Coordinador cancela un examen aún vigente. El examen permanece registrado con estado Cancelado y se solicita liberar la reserva del aula; si falla la liberación se informa para su conciliación, sin validar traslapes nuevos.

![Diagrama de actividades UC05 - Cancelar programación de examen](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dac-cu05.png)

**Código fuente UML:** [n1-m5-calendario-dac-cu05.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dac-cu05.wsd)


### UC06. Publicar calendario de exámenes

**Descripción:** La coordinación selecciona exámenes programados. El sistema comprueba sus datos y la reserva, cambia su estado a Publicado y habilita la consulta para alumnos y aplicadores autorizados.

![Diagrama de actividades UC06 - Publicar calendario de exámenes](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dac-cu06.png)

**Código fuente UML:** [n1-m5-calendario-dac-cu06.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dac-cu06.wsd)


### UC07. Consultar calendario personal de exámenes

**Descripción:** El alumno autenticado obtiene únicamente los exámenes publicados vinculados a los grupos en los que está inscrito. El resultado puede ser una agenda vacía.

![Diagrama de actividades UC07 - Consultar calendario personal de exámenes](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dac-cu07.png)

**Código fuente UML:** [n1-m5-calendario-dac-cu07.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dac-cu07.wsd)


### UC08. Consultar calendario del aplicador

**Descripción:** El profesor o aplicador consulta exclusivamente las evaluaciones publicadas que tiene asignadas. La agenda incluye grupo, asignatura, fecha, horario y aula.

![Diagrama de actividades UC08 - Consultar calendario del aplicador](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dac-cu08.png)

**Código fuente UML:** [n1-m5-calendario-dac-cu08.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dac-cu08.wsd)


### UC09. Consultar lista de asistencia

**Descripción:** El profesor selecciona un examen asignado. El sistema verifica autorización, consulta los inscritos y los criterios vigentes de elegibilidad; muestra la lista sin registrar asistencia ni calificaciones.

![Diagrama de actividades UC09 - Consultar lista de asistencia](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dac-cu09.png)

**Código fuente UML:** [n1-m5-calendario-dac-cu09.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dac-cu09.wsd)


## 8. Diagramas de secuencia 
Uno por caso de uso

### UC01. Definir ventanas de evaluación

**Descripción:** Ilustra el orden de mensajes del caso UC01, incluidos los módulos participantes, confirmaciones y respuestas alternativas cuando la operación no procede.

![Secuencia UC01: Definir ventanas de evaluación](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dse-cu01.png)

**Código fuente UML:** [n1-m5-calendario-dse-cu01.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dse-cu01.wsd)


### UC02. Asignar fecha, horario y aula

**Descripción:** Ilustra el orden de mensajes del caso UC02, incluidos los módulos participantes, confirmaciones y respuestas alternativas cuando la operación no procede.

![Secuencia UC02: Asignar fecha, horario y aula](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dse-cu02.png)

**Código fuente UML:** [n1-m5-calendario-dse-cu02.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dse-cu02.wsd)


### UC03. Validar conflictos de programación

**Descripción:** Ilustra el orden de mensajes del caso UC03, incluidos los módulos participantes, confirmaciones y respuestas alternativas cuando la operación no procede.

![Secuencia UC03: Validar conflictos de programación](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dse-cu03.png)

**Código fuente UML:** [n1-m5-calendario-dse-cu03.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dse-cu03.wsd)


### UC04. Modificar programación de examen

**Descripción:** Ilustra el orden de mensajes del caso UC04, incluidos los módulos participantes, confirmaciones y respuestas alternativas cuando la operación no procede.

![Secuencia UC04: Modificar programación de examen](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dse-cu04.png)

**Código fuente UML:** [n1-m5-calendario-dse-cu04.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dse-cu04.wsd)


### UC05. Cancelar programación de examen

**Descripción:** Ilustra el orden de mensajes del caso UC05, incluidos los módulos participantes, confirmaciones y respuestas alternativas cuando la operación no procede.

![Secuencia UC05: Cancelar programación de examen](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dse-cu05.png)

**Código fuente UML:** [n1-m5-calendario-dse-cu05.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dse-cu05.wsd)


### UC06. Publicar calendario de exámenes

**Descripción:** Ilustra el orden de mensajes del caso UC06, incluidos los módulos participantes, confirmaciones y respuestas alternativas cuando la operación no procede.

![Secuencia UC06: Publicar calendario de exámenes](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dse-cu06.png)

**Código fuente UML:** [n1-m5-calendario-dse-cu06.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dse-cu06.wsd)


### UC07. Consultar calendario personal

**Descripción:** Ilustra el orden de mensajes del caso UC07, incluidos los módulos participantes, confirmaciones y respuestas alternativas cuando la operación no procede.

![Secuencia UC07: Consultar calendario personal](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dse-cu07.png)

**Código fuente UML:** [n1-m5-calendario-dse-cu07.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dse-cu07.wsd)


### UC08. Consultar calendario del aplicador

**Descripción:** Ilustra el orden de mensajes del caso UC08, incluidos los módulos participantes, confirmaciones y respuestas alternativas cuando la operación no procede.

![Secuencia UC08: Consultar calendario del aplicador](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dse-cu08.png)

**Código fuente UML:** [n1-m5-calendario-dse-cu08.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dse-cu08.wsd)


### UC09. Consultar lista de asistencia

**Descripción:** Ilustra el orden de mensajes del caso UC09, incluidos los módulos participantes, confirmaciones y respuestas alternativas cuando la operación no procede.

![Secuencia UC09: Consultar lista de asistencia](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dse-cu09.png)

**Código fuente UML:** [n1-m5-calendario-dse-cu09.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dse-cu09.wsd)


## 9. Diagramas de componentes
Uno por cada caso de uso

### UC01. Definir ventanas de evaluación

**Descripción:** Muestra la interfaz de administración, el gestor de ventanas y sus dependencias de Periodos Escolares y Catálogo de Exámenes para registrar fechas válidas.

![Diagrama de componentes UC01 - Definir ventanas de evaluación](../docs/architecture/diagrams/nivel-2-especiales/n2-m5-calendario-dco-cu01.png)

**Código fuente UML:** [n2-m5-calendario-dco-cu01.wsd](../docs/architecture/diagrams/nivel-2-especiales/n2-m5-calendario-dco-cu01.wsd)


### UC02. Asignar fecha, horario y aula

**Descripción:** Describe los componentes que consultan asignaturas, inscripciones, profesores y aulas para programar el examen, previa validación de conflictos.

![Diagrama de componentes UC02 - Asignar fecha, horario y aula](../docs/architecture/diagrams/nivel-2-especiales/n2-m5-calendario-dco-cu02.png)

**Código fuente UML:** [n2-m5-calendario-dco-cu02.wsd](../docs/architecture/diagrams/nivel-2-especiales/n2-m5-calendario-dco-cu02.wsd)


### UC03. Validar conflictos de programación

**Descripción:** Representa las dependencias del validador para comprobar solapamientos de alumnos y profesores, así como disponibilidad y aforo de aulas.

![Diagrama de componentes UC03 - Validar conflictos de programación](../docs/architecture/diagrams/nivel-2-especiales/n2-m5-calendario-dco-cu03.png)

**Código fuente UML:** [n2-m5-calendario-dco-cu03.wsd](../docs/architecture/diagrams/nivel-2-especiales/n2-m5-calendario-dco-cu03.wsd)


### UC04. Modificar programación de examen

**Descripción:** Expone cómo el gestor recupera un examen, valida el cambio y coordina la actualización de su reserva de aula.

![Diagrama de componentes UC04 - Modificar programación de examen](../docs/architecture/diagrams/nivel-2-especiales/n2-m5-calendario-dco-cu04.png)

**Código fuente UML:** [n2-m5-calendario-dco-cu04.wsd](../docs/architecture/diagrams/nivel-2-especiales/n2-m5-calendario-dco-cu04.wsd)


### UC05. Cancelar programación de examen

**Descripción:** Identifica los componentes que registran la cancelación y solicitan liberar la reserva correspondiente, conservando historial.

![Diagrama de componentes UC05 - Cancelar programación de examen](../docs/architecture/diagrams/nivel-2-especiales/n2-m5-calendario-dco-cu05.png)

**Código fuente UML:** [n2-m5-calendario-dco-cu05.wsd](../docs/architecture/diagrams/nivel-2-especiales/n2-m5-calendario-dco-cu05.wsd)


### UC06. Publicar calendario de exámenes

**Descripción:** Muestra el proceso de revisión y publicación de exámenes programados mediante el gestor y el repositorio.

![Diagrama de componentes UC06 - Publicar calendario de exámenes](../docs/architecture/diagrams/nivel-2-especiales/n2-m5-calendario-dco-cu06.png)

**Código fuente UML:** [n2-m5-calendario-dco-cu06.wsd](../docs/architecture/diagrams/nivel-2-especiales/n2-m5-calendario-dco-cu06.wsd)


### UC07. Consultar calendario personal

**Descripción:** Presenta los componentes que consultan la carga inscrita del alumno y filtran sus exámenes publicados.

![Diagrama de componentes UC07 - Consultar calendario personal](../docs/architecture/diagrams/nivel-2-especiales/n2-m5-calendario-dco-cu07.png)

**Código fuente UML:** [n2-m5-calendario-dco-cu07.wsd](../docs/architecture/diagrams/nivel-2-especiales/n2-m5-calendario-dco-cu07.wsd)


### UC08. Consultar calendario del aplicador

**Descripción:** Identifica la interfaz y el servicio que recuperan los exámenes publicados asignados al profesor o aplicador.

![Diagrama de componentes UC08 - Consultar calendario del aplicador](../docs/architecture/diagrams/nivel-2-especiales/n2-m5-calendario-dco-cu08.png)

**Código fuente UML:** [n2-m5-calendario-dco-cu08.wsd](../docs/architecture/diagrams/nivel-2-especiales/n2-m5-calendario-dco-cu08.wsd)


### UC09. Consultar lista de asistencia

**Descripción:** Expone la consulta de exámenes asignados y de alumnos inscritos, así como la verificación de requisitos de presentación.

![Diagrama de componentes UC09 - Consultar lista de asistencia](../docs/architecture/diagrams/nivel-2-especiales/n2-m5-calendario-dco-cu09.png)

**Código fuente UML:** [n2-m5-calendario-dco-cu09.wsd](../docs/architecture/diagrams/nivel-2-especiales/n2-m5-calendario-dco-cu09.wsd)


## 10. Diagrama de clases

Representa **VentanaEvaluacion** y **ExamenProgramado** como clases persistentes del módulo; **GestorProgramacion**, **ValidadorConflictos** y **ServicioConsulta** describen responsabilidades de coordinación. Los catálogos externos se incluyen solo como referencias de integración.

**Consistencia:** `VentanaEvaluacion` contiene `idPeriodo`, `idTipoExamen`, fechas y estado; `ExamenProgramado` incluye `idVentana`, referencias académicas, programación opcional, reserva de aula, `fechaPublicacion` y `EstadoExamen`. `SinProgramar` y `Borrador` son estados persistentes, por lo que algunos campos son opcionales. **No se define clase ni entidad de historial de cambios.**

**Descripción:** Las clases y sus estados son consistentes con los campos persistentes del diccionario y las relaciones conceptuales del ER.

![Clases del módulo calendario](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dcl.png)

**Código fuente UML:** [n1-m5-calendario-dcl.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-dcl.wsd)


## 11. Diagramas de estados

### Estado de ExamenProgramado

#### Descripción
Incluye **Sin programar**, para una evaluación prevista aún sin fecha ni aula. Las transiciones posteriores contemplan programación, publicación, aplicación y cancelación.

![Estados de examen](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-des-examen.png)

**Código fuente UML:** [n1-m5-calendario-des-examen.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-des-examen.wsd)


### Estado de VentanaEvaluacion

#### Descripción 
Distingue **Borrador** de **Configurada**. Guardar fechas no equivale a habilitar una ventana; se requiere autorización y que llegue la fecha de inicio.

![Estados de ventana de evaluación](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-des-ventana.png)

**Código fuente UML:** [n1-m5-calendario-des-ventana.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m5-calendario-des-ventana.wsd)


## 12. Modelo entidad-relación

### Alcance y entidades

Solo existen **dos entidades propias del módulo**: `VENTANA_EVALUACION` y `EXAMEN_PROGRAMADO`. Una ventana puede incluir cero o más exámenes; cada examen pertenece a una ventana. Los identificadores de periodo escolar, asignatura, grupo, profesor, tipo de examen y reserva de aula son **referencias externas**, no tablas recreadas por Calendario.

Las modificaciones actualizan el registro y la cancelación establece el estado `Cancelado`, sin entidad adicional de historial.

**Descripción:** El modelo muestra las cardinalidades, las dos entidades de Calendario y sus referencias lógicas a entidades administradas por otros módulos.

![Modelo entidad-relación del Módulo 5 Calendario de Exámenes](../docs/architecture/diagrams/nivel-2-especiales/n2-m5-calendario-der.png)

**Código fuente UML:** [Ver n2-m5-calendario-der.wsd](../docs/architecture/diagrams/nivel-2-especiales/n2-m5-calendario-der.wsd)


### Cardinalidades esenciales

| Asociación | Cardinalidad propuesta | Regla |
|---|---|---|
| PeriodoEscolar → VentanaEvaluacion | 1 a 0..N | Cada ventana pertenece a un periodo existente. |
| TipoExamen → VentanaEvaluacion | 1 a 0..N | Una ventana es de un tipo del catálogo. |
| VentanaEvaluacion → ExamenProgramado | 1 a 0..N | Un examen siempre pertenece a una ventana. |
| Asignatura, Grupo, TipoExamen → ExamenProgramado | 1 a 0..N | Cada examen referencia un registro válido de cada catálogo. |
| Profesor → ExamenProgramado | 0..1 antes de programar | El aplicador puede faltar en `SinProgramar`. |
| ReservaAula ↔ ExamenProgramado | 0..1 por examen | La reserva se confirma al programar. |


## 13. Datos, metadatos y reglas

### Propiedad y captura de los datos

El módulo **almacena** ventanas y exámenes; obtiene el resto de información de los módulos responsables. Los datos del examen se capturan por la administración mediante un formulario con listas provenientes de catálogos externos. Los roles de consulta no pueden modificar esos registros.

### Diccionario de datos: `VentanaEvaluacion`

| Campo | Tipo sugerido | Obligatorio | Descripción y condición |
|---|---|---|---|
| `idVentana` | UUID (PK) | Sí | Identificador único del registro. |
| `idPeriodo` | UUID (REF externa) | Sí | Referencia a un periodo escolar existente. |
| `idTipoExamen` | UUID (REF externa) | Sí | Tipo de examen habilitado en el catálogo. |
| `fechaInicio` | Date | No en Borrador | Al configurar debe pertenecer al periodo escolar. |
| `fechaFin` | Date | No en Borrador | Al configurar debe ser posterior o igual a fechaInicio. |
| `estado` | EstadoVentana | Sí | Borrador, Configurada, Habilitada, Finalizada. |

### Diccionario de datos: `ExamenProgramado`

| Campo | Tipo sugerido | Obligatorio | Descripción y condición |
|---|---|---|---|
| `idExamen` | UUID (PK) | Sí | Identificador único de la evaluación. |
| `idVentana` | UUID (FK) | Sí | Ventana del mismo tipo y periodo del examen. |
| `idAsignatura` | UUID (REF externa) | Sí | Asignatura válida del catálogo. |
| `idGrupo` | UUID (REF externa) | Sí | Grupo vinculado con la oferta académica. |
| `idTipoExamen` | UUID (REF externa) | Sí | Tipo válido y consistente con la ventana. |
| `idProfesor` | UUID (REF externa) | No en SinProgramar | Aplicador identificado antes de programar. |
| `fecha` | Date | No en SinProgramar | Dentro de la ventana de evaluación. |
| `horaInicio` | Time | No en SinProgramar | Hora en formato 24 h, anterior a horaFin. |
| `horaFin` | Time | No en SinProgramar | Posterior a horaInicio. |
| `idReservaAula` | UUID (REF externa) | No en SinProgramar | Reserva confirmada por el Módulo de Aulas. |
| `estado` | EstadoExamen | Sí | SinProgramar, Programado, Publicado, Realizado, Cancelado. |
| `fechaPublicacion` | DateTime | No | Fecha y hora en la que se publica, si corresponde. |

### Metadatos comunes

| Metadato | Aplicación |
|---|---|
| Identificador y unicidad | PK no reutilizable en cada entidad propia. |
| Formato y dominio | UUID y representación ISO 8601 para fechas; enumeraciones para estados. |
| Procedencia | Módulo dueño de cada dato externo. |
| Nulabilidad según estado | SinProgramar y Borrador admiten campos pendientes. |
| Restricciones y permisos | Comprobaciones antes de publicar, cambiar o consultar. |
| Integridad de referencias | Validación con módulos propietarios; no se duplican catálogos. |

### Reglas de negocio

| Regla | Definición | UC |
|---|---|---|
| RN-01 | Las ventanas se configuran dentro de periodos escolares existentes. | UC01 |
| RN-02 | El tipo de examen proviene del Catálogo de Exámenes. | UC01, UC02 |
| RN-03 | Borrador permite guardar fechas incompletas sin habilitar la ventana. | UC01 |
| RN-04 | Para configurar una ventana, fechaInicio ≤ fechaFin y ambas deben cumplir el calendario escolar. | UC01 |
| RN-05 | SinProgramar permite conservar una evaluación prevista sin hora, fecha, aplicador ni reserva. | UC02 |
| RN-06 | La fecha del examen debe corresponder a su ventana y horaInicio debe ser anterior a horaFin. | UC02, UC04 |
| RN-07 | No se permiten dos exámenes empalmados para el mismo estudiante o aplicador. | UC02, UC03, UC04 |
| RN-08 | Disponibilidad y aforo de aulas se validan desde Aulas y Grupos. | UC02, UC03, UC04 |
| RN-09 | Para publicar un examen, deben estar completos fecha, horas, aplicador y reserva confirmada. | UC06 |
| RN-10 | Una modificación de horario o aula requiere volver a validar y coordinar el cambio de reserva. | UC04 |
| RN-11 | Cancelar fija el estado Cancelado y solicita liberar el espacio; no valida traslapes. | UC05 |
| RN-12 | Solo se consultan evaluaciones publicadas y autorizadas según alumno o aplicador. | UC07, UC08 |
| RN-13 | Las listas muestran inscritos y elegibilidad cuando haya datos; no registran calificaciones ni asistencia. | UC09 |
| RN-14 | Si una reserva se confirma pero falla el registro del examen, se debe revertir o conciliar la asignación. | UC02, UC04 |

### Reglas de captura

- Las fechas se seleccionan conforme al periodo escolar y al tipo de evaluación.
- Se impide confirmar un horario con hora final anterior o igual a la inicial.
- Los campos obligatorios cambian según el estado; `SinProgramar` no puede publicarse.
- Las listas y permisos se consultan en los módulos responsables.

## 14. Relación con otros módulos

El módulo **coordina la programación**, mientras los otros administran sus propios datos. Las interacciones son parte del diseño, no servicios ya desplegados.

| Módulo | Dato o servicio recibido | Uso en Calendario |
|---|---|---|
| Inicio de sesión / Autenticación (Equipo 1) | Identidad y roles | Restringe administración y consultas. |
| Alumnos (Equipo 1) | Referencia de estudiante | Identifica al alumno mediante su inscripción. |
| Periodos Escolares (Equipo 2) | Periodo vigente y fechas | Enmarca las ventanas de evaluación. |
| Inscripciones (Equipo 2) | Grupos, alumnos inscritos | Traslapes, agenda personal y listas. |
| Profesores (Equipo 3) | Identificador y estado del docente | Verifica al aplicador. |
| Asignaturas (Equipo 4) | Materias vigentes | Asocia cada examen a una asignatura. |
| Aulas y Grupos (Equipo 5) | Disponibilidad, capacidad, reserva | Reserva, modifica o libera espacio. |
| Catálogo de Exámenes (Equipo 6) | Tipos y criterios | Define tipo de evaluación y elegibilidad. |
| Registro de Calificaciones (Equipo 6) | Consulta de exámenes | Puede utilizar las referencias a la evaluación; las notas quedan fuera del módulo. |


## 15. Coherencia del diseño

- **Casos de uso:** nueve operaciones, con modificación y cancelación separadas. UC03 se incluye desde UC02 y UC04.
- **Requerimientos:** ocho RF cubren los nueve casos; RF-06 abarca UC04 y UC05.
- **Clases y ER:** los atributos de VentanaEvaluacion y ExamenProgramado coinciden en significado con el diccionario. Las demás referencias son externas.
- **Estados:** `SinProgramar` y `Borrador` figuran en los diagramas, enumeraciones y reglas de nulabilidad.
- **Persistencia:** no se crea entidad de historial de cambios. La cancelación conserva el registro con estado actual `Cancelado`.
- **Aulas:** Calendario valida conflictos académicos y solicita reserva; Aulas administra espacio, capacidad y ocupación.
- **Entorno:** esta documentación modela la solución, no demuestra una implementación, disponibilidad operativa ni rendimiento medido.

## 16. Glosario y abreviaturas

| Término | Descripción |
|---|---|
| EX-PAR | Examen parcial. |
| EX-ORD | Examen ordinario. |
| EX-EXT | Examen extraordinario. |
| EX-TS | Examen a título de suficiencia. |
| RF | Requerimiento funcional. |
| RNF | Requerimiento no funcional. |
| UC | Caso de uso. |
| UML | Lenguaje Unificado de Modelado. |
| DCU / DAC / DSE / DCO / DCL / DES | Diagramas de casos de uso, actividades, secuencia, componentes, clases y estados. |
| Ventana de evaluación | Periodo de fechas para un tipo de examen en un periodo escolar. |
| Programación | Asignación de grupo, fecha, horario, aplicador y reserva. |
| PK / FK | Llave primaria / llave foránea. |
| Referencia externa | Identificador que apunta a información administrada por otro módulo. |

## 17. Requerimientos no funcionales

Los siguientes son **criterios de calidad propuestos**, no resultados de pruebas de un sistema implementado. Deben validarse en caso de desarrollo.

| ID | Categoría | Criterio propuesto | Cómo se comprobaría |
|---|---|---|---|
| **RNF-01** | Seguridad | Cada operación administrativa requiere autenticación y rol autorizado. Las consultas personales se limitan al titular o aplicador asignado. | Pruebas de acceso permitido/denegado. |
| **RNF-02** | Rendimiento | El 95 % de las consultas de calendario debería responder en máximo 3 segundos bajo una carga de prueba definida. | Pruebas de rendimiento con métricas de latencia. |
| **RNF-03** | Validaciones | El 95 % de las comprobaciones de conflictos y aforo debería responder en máximo 5 segundos en el entorno de prueba acordado. | Medición del tiempo de validación de UC03. |
| **RNF-04** | Integridad | Ningún examen debe quedar confirmado con una reserva rechazada o inexistente; los fallos entre módulos deben conciliarse. | Pruebas de errores y compensación de reservas. |
| **RNF-05** | Privacidad | Los listados de alumnos solo se muestran al aplicador autorizado; no se exponen otras agendas personales. | Pruebas de autorización por identificador y rol. |
| **RNF-06** | Usabilidad | Los formularios deben explicar campos obligatorios y errores de validación, sin perder los datos capturados ante un rechazo. | Pruebas de usabilidad con escenarios de error. |
| **RNF-07** | Compatibilidad | Las vistas de consulta deben adaptarse a equipos de escritorio y móviles mediante interfaz web responsiva. | Revisión en distintos tamaños de pantalla. |
| **RNF-08** | Mantenibilidad | Los cambios en catálogos externos deben resolverse mediante referencias e interfaces definidas, sin duplicar maestros de datos. | Revisión arquitectónica e integración. |
