# MÓDULO CALENDARIO DE EXÁMENES

>
> Equipo 5
> (Jorge Uriel Vidal Morales, Melany Joana Toledo Escamilla, Alan Daniel Salas Gutierrez, Samuel Riveroll Vargas)
>

## Resumen
El **Módulo de Calendario de Exámenes** es la base para la planificación, organización y publicación de las evaluaciones académicas dentro del sistema de control escolar universitario. Su objetivo principal es automatizar y gestionar la programación de los diferentes tipos de evaluaciones (parciales, ordinarios, extraordinarios y título de suficiencia), garantizando la disponibilidad de aulas, evitando el traslape de horarios para alumnos y docentes, y facilitando la consulta centralizada en tiempo real.

## Objetivo y Alcance
### Objetivo
Automatizar y gestionar la planificación, organización y publicación de las evaluaciones académicas, asegurando la disponibilidad de espacios y evitando cruces de horarios para la comunidad estudiantil y docente.

### Alcance
Comprende la definición de periodos de evaluación, asignación de fechas, horarios y aulas, detección automática de conflictos por traslapes, publicación de calendarios y consultas personalizadas para alumnos, profesores y administradores.

## Requerimientos funcionales 
1. **RF-01 Programación de Periodos de Exámenes:** Permitir a la administración definir las ventanas de fechas hábiles para exámenes parciales y finales según el calendario lectivo.
2. **RF-02 Asignación de Horarios y Aulas:** Permitir la asignación de fecha, hora inicio/fin y aula física o virtual para cada asignatura.
3. **RF-03 Detección Automática de Conflictos (Validación de Traslape):** Validar que ningún estudiante o profesor tenga dos exámenes programados en el mismo bloque horario.
4. **RF-04 Consulta Personalizada del Estudiante:** Visualización del calendario de exámenes individual filtrado por la carga académica inscrita del alumno.
5. **RF-05 Consulta del Docente / Aplicador:** Visualización del calendario de aplicación de exámenes asignados y lista de asistencia.

### Actores
| Actor | Descripción |
|---|---|
| Administrador / Coordinador | Personal administrativo o académico autorizado para gestionar la programación de evaluaciones dentro del sistema de control escolar. Es responsable de organizar los calendarios de exámenes conforme a los periodos y lineamientos académicos establecidos. |
| Alumno | Estudiante inscrito en un programa educativo de la UAEMéx, con una carga académica registrada en el sistema. Es el usuario al que corresponde la información de las evaluaciones de sus asignaturas. |
| Profesor / Aplicador | Personal académico autorizado para aplicar o supervisar evaluaciones. Se encuentra vinculado a las asignaturas o grupos que tiene asignados y es responsable de la aplicación de los exámenes correspondientes. |


## Diagrama de casos de uso

El diagrama presenta nueve casos de uso del Calendario de Exámenes. El Administrador / Coordinador configura ventanas de evaluación, programa, modifica, cancela y publica. El alumno consulta su calendario personal, mientras que el profesor o aplicador consulta su calendario de exámenes y las listas de asistencia.

![Diagrama de casos de uso del Módulo 5. Calendario de Exámenes](resources/imgs/m5_calendario_de_examenes/m5_calendarioExs_casos_uso.png)
**Código fuente UML:** [casos_uso.uml](./resources/uml/m5_calendario_de_examenes/casos_de_uso.uml)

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


##  Diagramas de Contexto (Nivel 0 y Nivel 1)

![ Diagramas de Contexto (Nivel 0 y Nivel 1) Módulo 5. Calendario de Exámenes](resources/imgs/m5_calendario_de_examenes/m5_CalendarioExs_contexto.png)
**Código fuente UML:** [m5_CalendarioExs_contexto.uml](resources/uml/m5_calendario_de_examenes/m5_CalendarioExs_contexto.uml)


### Descripción
### Diagrama de Nivel 0 (Contexto)

* **Módulo de Aulas:** Mantiene una comunicación bidireccional solicitando disponibilidad de espacios y devolviendo el catálogo de aulas activas e instaladas.
  
* **Módulo de Inscripciones:** Provee la carga académica de asignaturas y la lista de grupos asociados tanto a alumnos como a docentes.
  
* **Servicio de Autenticación:** Transmite la validación de identidad y el rol activo del usuario para determinar los permisos de operación dentro del sistema.
  
* **Sistema de Control Escolar (Calendario de Exámenes):** Procesa los datos recibidos para programar las evaluaciones y coordinar los recursos.
  
* **Servicio de Notificaciones:** Recibe la emisión de avisos y alertas del calendario para distribuirlos a los usuarios involucrados.
  

### Diagrama de Nivel 1 (Contenedores / Subsistemas)

* **Actores (Profesor/Aplicador, Administrador/Coordinador, ALUMNOS):** Interfazan con el sistema mediante peticiones seguras (`HTTP/S`) hacia la capa cliente.
  
* **Frontend Web:** Captura las interacciones de los usuarios y distribuye las peticiones mediante llamadas `HTTP/REST` hacia los servicios backend.
  
* **Servicios de Administración:** Gestionan la persistencia de configuraciones, modificaciones de periodos y parámetros.
  
  
* **Servicio de Programación:** Registra los eventos de examen, coordina la validación de espacios y publica eventos hacia la Cola de Mensajes.
  
* **Validador de Conflicto:** Proceso automatizado que interactúa con el Módulo de Aulas para asegurar la disponibilidad sin cruce de horarios.
  
* **Cola de Mensajes & Notificaciones:** Asincroniza la entrega de eventos hacia el Servicio de Notificaciones.


## Diagramas de componentes (uno por cada caso de uso)

### UC01. Definir ventanas de evaluación

**Descripción:** Muestra la interfaz de administración, el gestor de ventanas y sus dependencias de Periodos Escolares y Catálogo de Exámenes para registrar fechas válidas.

![Diagrama de componentes UC01 - Definir ventanas de evaluación](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dco-cu01.png)

**Código fuente UML:** [n1-m5-calendario-dco-cu01.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dco-cu01.uml)


### UC02. Asignar fecha, horario y aula

**Descripción:** Describe los componentes que consultan asignaturas, inscripciones, profesores y aulas para programar el examen, previa validación de conflictos.

![Diagrama de componentes UC02 - Asignar fecha, horario y aula](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dco-cu02.png)

**Código fuente UML:** [n1-m5-calendario-dco-cu02.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dco-cu02.uml)


### UC03. Validar conflictos de programación

**Descripción:** Representa las dependencias del validador para comprobar solapamientos de alumnos y profesores, así como disponibilidad y aforo de aulas.

![Diagrama de componentes UC03 - Validar conflictos de programación](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dco-cu03.png)

**Código fuente UML:** [n1-m5-calendario-dco-cu03.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dco-cu03.uml)


### UC04. Modificar programación de examen

**Descripción:** Expone cómo el gestor recupera un examen, valida el cambio y coordina la actualización de su reserva de aula.

![Diagrama de componentes UC04 - Modificar programación de examen](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dco-cu04.png)

**Código fuente UML:** [n1-m5-calendario-dco-cu04.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dco-cu04.uml)


### UC05. Cancelar programación de examen

**Descripción:** Identifica los componentes que registran la cancelación y solicitan liberar la reserva correspondiente, conservando historial.

![Diagrama de componentes UC05 - Cancelar programación de examen](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dco-cu05.png)

**Código fuente UML:** [n1-m5-calendario-dco-cu05.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dco-cu05.uml)


### UC06. Publicar calendario de exámenes

**Descripción:** Muestra el proceso de revisión y publicación de exámenes programados mediante el gestor y el repositorio.

![Diagrama de componentes UC06 - Publicar calendario de exámenes](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dco-cu06.png)

**Código fuente UML:** [n1-m5-calendario-dco-cu06.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dco-cu06.uml)


### UC07. Consultar calendario personal

**Descripción:** Presenta los componentes que consultan la carga inscrita del alumno y filtran sus exámenes publicados.

![Diagrama de componentes UC07 - Consultar calendario personal](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dco-cu07.png)

**Código fuente UML:** [n1-m5-calendario-dco-cu07.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dco-cu07.uml)


### UC08. Consultar calendario del aplicador

**Descripción:** Identifica la interfaz y el servicio que recuperan los exámenes publicados asignados al profesor o aplicador.

![Diagrama de componentes UC08 - Consultar calendario del aplicador](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dco-cu08.png)

**Código fuente UML:** [n1-m5-calendario-dco-cu08.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dco-cu08.uml)


### UC09. Consultar lista de asistencia

**Descripción:** Expone la consulta de exámenes asignados y de alumnos inscritos, así como la verificación de requisitos de presentación.

![Diagrama de componentes UC09 - Consultar lista de asistencia](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dco-cu09.png)

**Código fuente UML:** [n1-m5-calendario-dco-cu09.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dco-cu09.uml)

## Diagramas de secuencia (uno por caso de uso)

### UC01. Definir ventanas de evaluación

**Descripción:** Ilustra el orden de mensajes del caso UC01, incluidos los módulos participantes, confirmaciones y respuestas alternativas cuando la operación no procede.

![Secuencia UC01: Definir ventanas de evaluación](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dse-cu01.png)

**Código fuente UML:** [n1-m5-calendario-dse-cu01.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dse-cu01.uml)


### UC02. Asignar fecha, horario y aula

**Descripción:** Ilustra el orden de mensajes del caso UC02, incluidos los módulos participantes, confirmaciones y respuestas alternativas cuando la operación no procede.

![Secuencia UC02: Asignar fecha, horario y aula](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dse-cu02.png)

**Código fuente UML:** [n1-m5-calendario-dse-cu02.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dse-cu02.uml)


### UC03. Validar conflictos de programación

**Descripción:** Ilustra el orden de mensajes del caso UC03, incluidos los módulos participantes, confirmaciones y respuestas alternativas cuando la operación no procede.

![Secuencia UC03: Validar conflictos de programación](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dse-cu03.png)

**Código fuente UML:** [n1-m5-calendario-dse-cu03.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dse-cu03.uml)


### UC04. Modificar programación de examen

**Descripción:** Ilustra el orden de mensajes del caso UC04, incluidos los módulos participantes, confirmaciones y respuestas alternativas cuando la operación no procede.

![Secuencia UC04: Modificar programación de examen](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dse-cu04.png)

**Código fuente UML:** [n1-m5-calendario-dse-cu04.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dse-cu04.uml)


### UC05. Cancelar programación de examen

**Descripción:** Ilustra el orden de mensajes del caso UC05, incluidos los módulos participantes, confirmaciones y respuestas alternativas cuando la operación no procede.

![Secuencia UC05: Cancelar programación de examen](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dse-cu05.png)

**Código fuente UML:** [n1-m5-calendario-dse-cu05.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dse-cu05.uml)


### UC06. Publicar calendario de exámenes

**Descripción:** Ilustra el orden de mensajes del caso UC06, incluidos los módulos participantes, confirmaciones y respuestas alternativas cuando la operación no procede.

![Secuencia UC06: Publicar calendario de exámenes](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dse-cu06.png)

**Código fuente UML:** [n1-m5-calendario-dse-cu06.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dse-cu06.uml)


### UC07. Consultar calendario personal

**Descripción:** Ilustra el orden de mensajes del caso UC07, incluidos los módulos participantes, confirmaciones y respuestas alternativas cuando la operación no procede.

![Secuencia UC07: Consultar calendario personal](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dse-cu07.png)

**Código fuente UML:** [n1-m5-calendario-dse-cu07.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dse-cu07.uml)


### UC08. Consultar calendario del aplicador

**Descripción:** Ilustra el orden de mensajes del caso UC08, incluidos los módulos participantes, confirmaciones y respuestas alternativas cuando la operación no procede.

![Secuencia UC08: Consultar calendario del aplicador](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dse-cu08.png)

**Código fuente UML:** [n1-m5-calendario-dse-cu08.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dse-cu08.uml)


### UC09. Consultar lista de asistencia

**Descripción:** Ilustra el orden de mensajes del caso UC09, incluidos los módulos participantes, confirmaciones y respuestas alternativas cuando la operación no procede.

![Secuencia UC09: Consultar lista de asistencia](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dse-cu09.png)

**Código fuente UML:** [n1-m5-calendario-dse-cu09.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dse-cu09.uml)


## Diagramas de estados

### Estado de ExamenProgramado

## Descripción
Incluye **Sin programar**, para una evaluación prevista aún sin fecha ni aula. Las transiciones posteriores contemplan programación, publicación, aplicación y cancelación.

![Estados de examen](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-des-examen.png)

**Código fuente UML:** [n1-m5-calendario-des-examen.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-des-examen.uml)


### Estado de VentanaEvaluacion

## Descripción 
Distingue **Borrador** de **Configurada**. Guardar fechas no equivale a habilitar una ventana; se requiere autorización y que llegue la fecha de inicio.

![Estados de ventana de evaluación](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-des-ventana.png)

**Código fuente UML:** [n1-m5-calendario-des-ventana.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-des-ventana.uml)


## Diagramas de actividades

Los siguientes diagramas describen el flujo de trabajo y los caminos alternativos de los **nueve casos de uso**. Los actores y los servicios son conceptuales: el proyecto documenta el diseño, no una implementación operativa. Los diagramas de contexto existentes no se modifican.

### UC01. Definir ventanas de evaluación

**Descripción:** El Administrador / Coordinador consulta el periodo escolar y los tipos de examen. Puede guardar la ventana como borrador o validarla; solo una ventana autorizada y dentro del intervalo previsto pasa a habilitada.

![Diagrama de actividades UC01 - Definir ventanas de evaluación](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dac-cu01.png)

**Código fuente UML:** [n1-m5-calendario-dac-cu01.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dac-cu01.uml)


### UC02. Asignar fecha, horario y aula

**Descripción:** El Administrador / Coordinador selecciona la evaluación, el grupo, el aplicador y el espacio. El sistema utiliza UC03, reserva el aula con el módulo responsable y registra el examen; si falla el registro, se solicita liberar la reserva.

![Diagrama de actividades UC02 - Asignar fecha, horario y aula](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dac-cu02.png)

**Código fuente UML:** [n1-m5-calendario-dac-cu02.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dac-cu02.uml)


### UC03. Validar conflictos de programación

**Descripción:** Este proceso interno es incluido por UC02 y UC04. Compara exámenes vigentes de alumnos y aplicadores, consulta inscritos y pide a Aulas y Grupos validar disponibilidad y aforo.

![Diagrama de actividades UC03 - Validar conflictos de programación](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dac-cu03.png)

**Código fuente UML:** [n1-m5-calendario-dac-cu03.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dac-cu03.uml)


### UC04. Modificar programación de examen

**Descripción:** El Administrador / Coordinador consulta el registro actual, propone cambios y vuelve a validar conflictos. La actualización de la reserva y la de la programación se coordinan para evitar inconsistencias.

![Diagrama de actividades UC04 - Modificar programación de examen](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dac-cu04.png)

**Código fuente UML:** [n1-m5-calendario-dac-cu04.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dac-cu04.uml)


### UC05. Cancelar programación de examen

**Descripción:** El Administrador / Coordinador cancela un examen aún vigente. El examen permanece registrado con estado Cancelado y se solicita liberar la reserva del aula; si falla la liberación se informa para su conciliación, sin validar traslapes nuevos.

![Diagrama de actividades UC05 - Cancelar programación de examen](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dac-cu05.png)

**Código fuente UML:** [n1-m5-calendario-dac-cu05.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dac-cu05.uml)


### UC06. Publicar calendario de exámenes

**Descripción:** La coordinación selecciona exámenes programados. El sistema comprueba sus datos y la reserva, cambia su estado a Publicado y habilita la consulta para alumnos y aplicadores autorizados.

![Diagrama de actividades UC06 - Publicar calendario de exámenes](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dac-cu06.png)

**Código fuente UML:** [n1-m5-calendario-dac-cu06.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dac-cu06.uml)


### UC07. Consultar calendario personal de exámenes

**Descripción:** El alumno autenticado obtiene únicamente los exámenes publicados vinculados a los grupos en los que está inscrito. El resultado puede ser una agenda vacía.

![Diagrama de actividades UC07 - Consultar calendario personal de exámenes](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dac-cu07.png)

**Código fuente UML:** [n1-m5-calendario-dac-cu07.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dac-cu07.uml)


### UC08. Consultar calendario del aplicador

**Descripción:** El profesor o aplicador consulta exclusivamente las evaluaciones publicadas que tiene asignadas. La agenda incluye grupo, asignatura, fecha, horario y aula.

![Diagrama de actividades UC08 - Consultar calendario del aplicador](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dac-cu08.png)

**Código fuente UML:** [n1-m5-calendario-dac-cu08.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dac-cu08.uml)


### UC09. Consultar lista de asistencia

**Descripción:** El profesor selecciona un examen asignado. El sistema verifica autorización, consulta los inscritos y los criterios vigentes de elegibilidad; muestra la lista sin registrar asistencia ni calificaciones.

![Diagrama de actividades UC09 - Consultar lista de asistencia](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dac-cu09.png)

**Código fuente UML:** [n1-m5-calendario-dac-cu09.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dac-cu09.uml)


## Diagrama de clases

### Descripción
El diagrama de clases representa las entidades `ExamenProgramado` y `VentanaEvaluacion`, sus estados y sus dependencias. Se considera `SinProgramar` como un estado persistente de una evaluación prevista sin programación definitiva; por ello, algunos campos relacionados con la fecha, el horario, el aplicador y el aula son opcionales hasta completar la asignación. El ciclo de una ventana también incluye `Borrador`, que permite conservar una configuración aún no habilitada. Ambos ciclos de vida coinciden con sus respectivos diagramas de estados.

![Clases del módulo calendario](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dcl.png)

**Código fuente UML:** [n1-m5-calendario-dcl.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dcl.uml)


## Consideraciones de integración
- Las ventanas de evaluación se configuran dentro de periodos escolares existentes.
- La asignación o liberación de un aula debe confirmarse con el módulo de Aulas y Grupos.
- El Catálogo de Exámenes define tipos y criterios de elegibilidad.
- Las consultas de alumnos y profesores exigen autorización por identidad y rol.
- La programación y la reserva del aula requieren conciliación cuando una de las dos operaciones falla.


## Modelo entidad-relación

### Descripción
El diagrama distingue dos entidades propias del Módulo 5: `VENTANA_EVALUACION` y `EXAMEN_PROGRAMADO`. Una ventana puede contener varios exámenes. Las modificaciones actualizan el registro del examen sin crear una entidad adicional. Las entidades de periodos, tipos de examen, asignaturas, grupos, profesores y reservas de aula están señaladas como **externas**: son referencias lógicas, no tablas que deba volver a crear el equipo 5. Este ER es una propuesta documental, no un esquema SQL implementado.

![Modelo entidad-relación del Módulo 5 Calendario de Exámenes](resources/imgs/m5_calendario_de_examenes/n2-m5-calendario-der.png)

**Código fuente UML:** [Ver n2-m5-calendario-der.uml](resources/uml/m5_calendario_de_examenes/n2-m5-calendario-der.uml)


### Cardinalidades y restricciones principales

| Relación | Cardinalidad | Explicación |
|---|---|---|
| PeriodoEscolar → VentanaEvaluacion | 1 a 0..N | Un periodo académico puede tener varias ventanas |
| TipoExamen → VentanaEvaluacion | 1 a 0..N | El mismo tipo puede aparecer en distintos periodos |
| VentanaEvaluacion → ExamenProgramado | 1 a 0..N | Cada examen queda asociado a una ventana |
| Asignatura / Grupo / Tipo → ExamenProgramado | 1 a 0..N | Cada examen referencia un registro vigente de cada catálogo |
| Profesor → ExamenProgramado | 0..1 por examen antes de programar | El aplicador puede faltar en SinProgramar |
| ReservaAula ↔ ExamenProgramado | 0..1 por examen | La reserva puede faltar en SinProgramar y debe confirmarse al programar |


## Datos, metadatos y reglas

### 1. Datos del módulo

El Módulo de Calendario de Exámenes **almacena** ventanas de evaluación y exámenes previstos o programados. Los registros de alumnos, grupos, profesores, asignaturas, tipos de examen, periodos y aulas son **propiedad de otros módulos**: en Calendario solo se guardan los identificadores de referencia necesarios para relacionarlos.

| Entidad | Propósito | Propiedad de los datos |
|---|---|---|
| `VentanaEvaluacion` | Fechas y estado de una ventana para un tipo de examen en un periodo | Calendario |
| `ExamenProgramado` | Examen previsto o agendado, con su ciclo de vida | Calendario |
| `PeriodoEscolar`, `TipoExamen`, `Asignatura`, `Grupo`, `Profesor`, `ReservaAula` | Catálogos y reservas referenciados por su identificador | Otros módulos; no se duplican |

### 2. Diccionario de datos y metadatos

#### 2.1. `VentanaEvaluacion`

| Campo | Tipo | ¿Obligatorio? | Origen / regla de validación |
|---|---|---|---|
| `idVentana` | UUID | Sí | Identificador único de Calendario; llave primaria |
| `idPeriodo` | UUID | Sí | Referencia al periodo registrado por Periodos Escolares |
| `idTipoExamen` | UUID | Sí | Tipo vigente consultado en Catálogo de Exámenes |
| `fechaInicio` | Date | No en Borrador | Si se configura, debe pertenecer al periodo escolar |
| `fechaFin` | Date | No en Borrador | Debe ser posterior o igual a fechaInicio |
| `estado` | EstadoVentana | Sí | `Borrador`, `Configurada`, `Habilitada` o `Finalizada` |

#### 2.2. `ExamenProgramado`

| Campo | Tipo | ¿Obligatorio? | Origen / regla de validación |
|---|---|---|---|
| `idExamen` | UUID | Sí | Identificador propio; llave primaria |
| `idVentana` | UUID | Sí | FK a VentanaEvaluacion; la fecha del examen debe respetar la ventana |
| `idAsignatura` | UUID | Sí | Referencia a Asignaturas; debe estar vigente |
| `idGrupo` | UUID | Sí | Referencia al grupo asociado a la oferta académica |
| `idTipoExamen` | UUID | Sí | Referencia al Catálogo; coherente con idVentana |
| `idProfesor` | UUID | No en SinProgramar | Debe identificarse un aplicador antes de publicar |
| `fecha` | Date | No en SinProgramar | Debe estar dentro de la ventana validada |
| `horaInicio` | Time | No en SinProgramar | Debe anteceder a horaFin |
| `horaFin` | Time | No en SinProgramar | Debe ser posterior a horaInicio |
| `idReservaAula` | UUID | No en SinProgramar | Referencia a reserva confirmada en Aulas y Grupos |
| `estado` | EstadoExamen | Sí | `SinProgramar`, `Programado`, `Publicado`, `Realizado` o `Cancelado` |
| `fechaPublicacion` | DateTime | Opcional | Se registra cuando el calendario se publica; metadato propuesto |

#### 2.3. Metadatos transversales

| Metadato | Definición | Aplicación |
|---|---|---|
| Identificador | Clave estable, única y no reutilizable | Entidades propias y referencias entre módulos |
| Tipo y formato | Representación de cada campo; fecha ISO 8601, hora de 24 h, UUID como propuesta | Validación de captura e interoperabilidad |
| Procedencia | Módulo responsable de la fuente del dato | Grupo e inscripciones desde Inscripciones/Aulas; tipo desde Catálogo |
| Obligatoriedad por estado | Condiciones para admitir campos nulos | SinProgramar y Borrador admiten datos pendientes |
| Permisos | Actor que puede consultar o modificar un dato | Administración, alumno y profesor según rol |
| Integridad referencial | Identificadores externos deben validarse contra su módulo dueño | Evita catálogos desactualizados o duplicados |

### 3. Reglas de negocio

| ID | Regla | Casos de uso |
|---|---|---|
| RN-01 | La ventana de evaluación pertenece a un periodo escolar existente; Calendario no crea semestres. | UC01 |
| RN-02 | Los tipos de examen se consultan al Catálogo de Exámenes, no se registran aquí. | UC01, UC02 |
| RN-03 | Una ventana puede guardarse como Borrador; no se habilita hasta que las fechas sean válidas y se autorice conforme al ciclo de estados. | UC01 |
| RN-04 | Las fechas de una ventana Configurada deben satisfacer inicio ≤ fin y las condiciones del periodo escolar. | UC01 |
| RN-05 | Un examen SinProgramar puede existir sin fecha, horario, aplicador ni reserva; solo puede publicarse cuando esté Programado y completo. | UC02, UC06 |
| RN-06 | El horario de un examen debe tener inicio anterior al fin y ubicarse en la ventana correspondiente. | UC02, UC04 |
| RN-07 | Antes de programar o modificar se verifican traslapes de alumnos y aplicadores tomando la carga inscrita y las programaciones vigentes. | UC02, UC03, UC04 |
| RN-08 | La disponibilidad y el aforo del aula se verifican con Aulas y Grupos. Calendario no administra las características del espacio. | UC02, UC03, UC04 |
| RN-09 | Un examen Programado o Publicado debe tener reserva de espacio confirmada y aplicador identificado. | UC02, UC06 |
| RN-10 | Los cambios de horario o aula repiten validaciones y coordinan la actualización de la reserva, sobre el mismo registro del examen. | UC04 |
| RN-11 | Cancelar un examen conserva su registro y solicita liberar la reserva; no requiere validar traslapes. | UC05 |
| RN-12 | Solo se publican programaciones completas y validadas; la consulta de alumnos y profesores se limita a sus registros autorizados. | UC06, UC07, UC08 |
| RN-13 | La lista de asistencia muestra inscritos y, cuando existan datos suficientes, elegibilidad; no registra asistencias ni notas. | UC09 |
| RN-14 | Cuando la reserva de aula se confirme pero falle el registro, se deberá revertir o conciliar la operación entre módulos. | UC02, UC04, UC05 |

### 4. Reglas de captura y permisos

| Rol | Operaciones permitidas en Calendario | Restricción |
|---|---|---|
| Administrador / Coordinador | Configurar ventanas, programar, modificar, cancelar y publicar | Debe estar autenticado y autorizado para la unidad o periodo correspondiente |
| Alumno | Consultar su calendario personal publicado | Solo grupos donde consta inscripción vigente |
| Profesor / Aplicador | Consultar calendario asignado y listas de asistencia | Solo evaluaciones donde figura como responsable |


## Relación con otros módulos

Calendario de Exámenes coordina la **programación de evaluaciones**, pero no reemplaza la administración de periodos, alumnos, asignaturas, tipos de examen ni reservas de espacios. Las relaciones siguientes son **interacciones de diseño**, no APIs implementadas.

| Módulo relacionado | Información intercambiada | Operación del Módulo 5 | Casos de uso |
|---|---|---|---|
| Inicio de sesión / Autenticación (Equipo 1) | Identidad y rol | Validar permisos de administración y consulta | Todos |
| Periodos escolares (Equipo 2) | Periodo vigente, fechas y situación del ciclo | Configurar ventanas de evaluación asociadas al periodo | UC01, UC02 |
| Inscripciones (Equipo 2) | Grupos y alumnos inscritos | Evaluar traslapes, filtrar calendario individual y recuperar lista de alumnos | UC02, UC03, UC04, UC07, UC09 |
| Profesores (Equipo 3) | Identificador y estado del docente | Comprobar el aplicador asignado | UC02, UC04, UC08 |
| Asignaturas (Equipo 4) | Identificador y datos básicos de la materia | Asociar el examen a una asignatura válida | UC02, UC07, UC08 |
| Aulas y Grupos (Equipo 5) | Disponibilidad, aforo e identificador de reserva | Solicitar, actualizar o liberar una reserva; no duplicar el catálogo de aulas | UC02, UC03, UC04, UC05 |
| Catálogo de Exámenes (Equipo 6) | Tipos de examen y reglas de elegibilidad | Validar tipos y requisitos de presentación | UC01, UC02, UC09 |
| Registro de Calificaciones (Equipo 6) | Referencia a evaluación aplicada/programada | Permitir que el módulo dueño consulte el examen; las calificaciones quedan fuera de Calendario | UC06, UC08, UC09 |
| Alumnos (Equipo 1) | Identificador de alumno vía Inscripciones | Vincular las consultas a la identidad del estudiante sin duplicar su expediente | UC07, UC09 |

### Diagrama de integración entre módulos

**Descripción:** Se muestran las principales dependencias de información de Calendario de Exámenes con los demás módulos, manteniendo la propiedad de sus datos. Esta vista complementaria **no reemplaza ni modifica los diagramas de contexto nivel 0 y nivel 1 existentes**.

![Relaciones del Módulo 5 Calendario con otros módulos](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-integracion.png)

**Código fuente UML:** [Ver n1-m5-calendario-integracion.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-integracion.uml)

### Consideraciones de integración

- **Sin duplicar catálogos:** las referencias a periodo, materia, tipo de examen, profesor, grupo y reserva son identificadores externos.
- **Sin duplicar responsabilidades:** Inscripciones conoce quién cursa un grupo; Aulas confirma reservas; Catálogo define tipos y requisitos; Calificaciones registra resultados.
- **Consistencia:** los cambios y cancelaciones deben sincronizar el estado del examen con la reserva de aula o activar el procedimiento de conciliación correspondiente.
- **Privacidad:** las consultas filtran resultados por identidad y roles autorizados.
- **Pendiente de acuerdo entre equipos:** nombres de identificadores, disponibilidad de los datos, reglas reglamentarias y mecanismo concreto de integración.


## Glosario y abreviaturas
| Término | Descripción |
|---|---|
| EX-PAR | Examen parcial. |
| EX-ORD | Examen ordinario. |
| EX-EXT | Examen extraordinario. |
| EX-TS | Examen a título de suficiencia. |
| Ventana de evaluación | Rango habilitable de fechas para cierta clase de examen. |
| Programación | Asignación de fecha, hora, grupo, aula y aplicador. |
| UML | Lenguaje Unificado de Modelado. |

## Requerimientos funcionales

1. **RF-01. Configuración de ventanas de evaluación:** El sistema deberá permitir al Administrador / Coordinador definir las ventanas de fechas para exámenes parciales, ordinarios, extraordinarios y a título de suficiencia dentro de un periodo escolar vigente, utilizando los tipos registrados en el Catálogo de Exámenes. Deberá permitir guardar una configuración como borrador y habilitarla cuando cumpla las condiciones correspondientes.
2. **RF-02. Asignación de fechas, horarios y aulas:** El sistema deberá permitir al Administrador / Coordinador programar un examen mediante la selección de asignatura, grupo, tipo de examen, fecha, hora de inicio, hora de finalización, aula y profesor o aplicador responsable.
3. **RF-03. Validación de conflictos de programación:** Antes de registrar o modificar un examen, el sistema deberá comprobar que no existan traslapes de horarios para los alumnos o profesores involucrados y consultar al Módulo de Aulas y Grupos para verificar disponibilidad y aforo. Si existe un conflicto, deberá impedir la programación e informar su causa.
4. **RF-04. Consulta personalizada del alumno:** El sistema deberá permitir al alumno autenticado consultar únicamente los exámenes publicados correspondientes a las asignaturas y grupos en los que se encuentre inscrito, mostrando fecha, horario y aula.
5. **RF-05. Consulta del profesor o aplicador:** El sistema deberá permitir al profesor o aplicador autenticado consultar los exámenes publicados que tenga asignados, incluyendo asignatura, grupo, fecha, horario y aula.
6. **RF-06. Modificación y cancelación de exámenes:** El sistema deberá permitir al Administrador / Coordinador modificar o cancelar programaciones existentes según su estado y permisos. Toda modificación deberá volver a ejecutar la validación de conflictos y actualizar la reserva de aula cuando corresponda. La cancelación deberá conservar el historial y solicitar la liberación del espacio asignado.
7. **RF-07. Publicación del calendario de exámenes:** El sistema deberá permitir al Administrador / Coordinador publicar programaciones previamente registradas y validadas, para que puedan ser consultadas por los alumnos y profesores autorizados.
8. **RF-08. Consulta de listas de asistencia:** El sistema deberá permitir al profesor o aplicador consultar la lista de alumnos inscritos y, cuando se disponga de los datos necesarios, habilitados para presentar un examen asignado, identificando grupo, asignatura y tipo de evaluación. La consulta no implica registrar asistencias ni calificaciones.

