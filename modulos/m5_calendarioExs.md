# Módulo Calendario de Exámenes

>
> Equipo 5
> (Jorge Uriel Vidal Morales, Melany Joana Toledo Escamilla, Alan Daniel Salas Gutierrez, Samuel Riveroll Vargas)
>
# Módulo Calendario de Exámenes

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


![Diagrama de casos de uso del Módulo 5. Calendario de Exámenes](resources/imgs/m5_calendario_de_examenes/m5_calendarioExs_casos_uso.png)
**Código fuente UML:** [casos_uso.uml](./resources/uml/m5_calendario_de_examenes/casos_de_uso.uml)

## Descripción
* **UC1: Definir periodos de exámenes:** Permite al Administrador/Coordinador establecer las ventanas de fechas hábiles para las distintas evaluaciones académicas (parciales, ordinarios, extraordinarios y título de suficiencia).
  
* **UC2: Asignar fecha, horario y aula a cada examen:** Permite fijar los parámetros espacio-temporales para la aplicación de cada evaluación dentro del calendario lectivo.
  
* **UC3: Validar conflictos (sin traslapes) `<<include>>`:** Proceso automatizado ejecutado durante la asignación o modificación para garantizar que ningún alumno o docente tenga evaluaciones empalmadas en el mismo bloque de tiempo.
  
* **UC4: Modificar o cancelar programación de examen:** Permite ajustar parámetros o suspender evaluaciones previamente registradas actualizando el estado de la agenda.
  
* **UC5: Publicar calendario de exámenes:** Hace oficial la programación para que quede disponible para consulta pública dentro del sistema.
  
* **UC6: Consultar calendario personal de exámenes:** Permite al Alumno visualizar las fechas, horarios y aulas asignadas únicamente para las asignaturas en las que se encuentra inscrito.
  
* **UC7: Consultar calendario de aplicación de exámenes:** Muestra al Profesor/Aplicador el cronograma de los exámenes donde participará como responsable o aplicador.
  
* **UC8: Consultar lista de asistencia:** Permite al Profesor/Aplicador obtener la relación oficial de alumnos habilitados para presentar la evaluación en el aula correspondiente.


##  Diagramas de Contexto (Nivel 0 y Nivel 1)

![ Diagramas de Contexto (Nivel 0 y Nivel 1) Módulo 5. Calendario de Exámenes](resources/imgs/m5_calendario_de_examenes/m5_CalendarioExs_contexto.png)
**Código fuente UML:** [m5_CalendarioExs_contexto.uml](resources/uml/m5_calendario_de_examenes/m5_CalendarioExs_contexto.uml)


## Descripción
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

**Descripción.** Ilustra el orden de mensajes del caso UC01, incluidos los módulos participantes, confirmaciones y respuestas alternativas cuando la operación no procede.

![Secuencia UC01: Definir ventanas de evaluación](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dse-cu01.png)

**Código fuente UML:** [n1-m5-calendario-dse-cu01.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dse-cu01.uml)


### UC02. Asignar fecha, horario y aula

**Descripción.** Ilustra el orden de mensajes del caso UC02, incluidos los módulos participantes, confirmaciones y respuestas alternativas cuando la operación no procede.

![Secuencia UC02: Asignar fecha, horario y aula](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dse-cu02.png)

**Código fuente UML:** [n1-m5-calendario-dse-cu02.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dse-cu02.uml)


### UC03. Validar conflictos de programación

**Descripción.** Ilustra el orden de mensajes del caso UC03, incluidos los módulos participantes, confirmaciones y respuestas alternativas cuando la operación no procede.

![Secuencia UC03: Validar conflictos de programación](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dse-cu03.png)

**Código fuente UML:** [n1-m5-calendario-dse-cu03.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dse-cu03.uml)


### UC04. Modificar programación de examen

**Descripción.** Ilustra el orden de mensajes del caso UC04, incluidos los módulos participantes, confirmaciones y respuestas alternativas cuando la operación no procede.

![Secuencia UC04: Modificar programación de examen](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dse-cu04.png)

**Código fuente UML:** [n1-m5-calendario-dse-cu04.wsd](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dse-cu04.uml)


### UC05. Cancelar programación de examen

**Descripción.** Ilustra el orden de mensajes del caso UC05, incluidos los módulos participantes, confirmaciones y respuestas alternativas cuando la operación no procede.

![Secuencia UC05: Cancelar programación de examen](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dse-cu05.png)

**Código fuente UML:** [n1-m5-calendario-dse-cu05.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dse-cu05.uml)


### UC06. Publicar calendario de exámenes

**Descripción.** Ilustra el orden de mensajes del caso UC06, incluidos los módulos participantes, confirmaciones y respuestas alternativas cuando la operación no procede.

![Secuencia UC06: Publicar calendario de exámenes](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dse-cu06.png)

**Código fuente UML:** [n1-m5-calendario-dse-cu06.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dse-cu06.uml)


### UC07. Consultar calendario personal

**Descripción.** Ilustra el orden de mensajes del caso UC07, incluidos los módulos participantes, confirmaciones y respuestas alternativas cuando la operación no procede.

![Secuencia UC07: Consultar calendario personal](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dse-cu07.png)

**Código fuente UML:** [n1-m5-calendario-dse-cu07.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dse-cu07.uml)


### UC08. Consultar calendario del aplicador

**Descripción.** Ilustra el orden de mensajes del caso UC08, incluidos los módulos participantes, confirmaciones y respuestas alternativas cuando la operación no procede.

![Secuencia UC08: Consultar calendario del aplicador](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dse-cu08.png)

**Código fuente UML:** [n1-m5-calendario-dse-cu08.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dse-cu08.uml)


### UC09. Consultar lista de asistencia

**Descripción.** Ilustra el orden de mensajes del caso UC09, incluidos los módulos participantes, confirmaciones y respuestas alternativas cuando la operación no procede.

![Secuencia UC09: Consultar lista de asistencia](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dse-cu09.png)

**Código fuente UML:** [n1-m5-calendario-dse-cu09.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dse-cu09.uml)


## Diagramas de estados

### Estado de ExamenProgramado

**Descripción.** Incluye **Sin programar**, solicitado por la observación del profesor, para una evaluación prevista aún sin fecha ni aula. Las transiciones posteriores contemplan programación, publicación, aplicación y cancelación.

![Estados de examen](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-des-examen.png)

**Código fuente UML:** [n1-m5-calendario-des-examen.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-des-examen.uml)


### Estado de VentanaEvaluacion

**Descripción.** Distingue **Borrador** de **Configurada**. Guardar fechas no equivale a habilitar una ventana; se requiere autorización y que llegue la fecha de inicio.

![Estados de ventana de evaluación](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-des-ventana.png)

**Código fuente UML:** [n1-m5-calendario-des-ventana.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-des-ventana.uml)


## Diagrama de clases

**Descripción.** Relaciona las entidades del calendario con sus servicios y referencias externas, sin duplicar los registros de asignaturas, grupos, profesores o reservas.

![Clases del módulo calendario](resources/imgs/m5_calendario_de_examenes/n1-m5-calendario-dcl.png)

**Código fuente UML:** [n1-m5-calendario-dcl.uml](resources/uml/m5_calendario_de_examenes/n1-m5-calendario-dcl.uml)


## Consideraciones de integración
- Las ventanas de evaluación se configuran dentro de periodos escolares existentes.
- La asignación o liberación de un aula debe confirmarse con el módulo de Aulas y Grupos.
- El Catálogo de Exámenes define tipos y criterios de elegibilidad.
- Las consultas de alumnos y profesores exigen autorización por identidad y rol.
- La programación y la reserva del aula requieren conciliación cuando una de las dos operaciones falla.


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

## Requerimientos no funcionales
- **RNF-01 — Seguridad:** permitir administración únicamente a usuarios autorizados.
- **RNF-02 — Integridad:** evitar registros contradictorios y validar conflictos antes de confirmar cambios.
- **RNF-03 — Trazabilidad:** conservar historial de modificaciones, cancelaciones y responsables.
- **RNF-04 — Concurrencia:** admitir consultas simultáneas al publicarse calendarios.
- **RNF-05 — Consistencia:** mantener sincronizadas las reservas de aulas y las evaluaciones.
- **RNF-06 — Usabilidad:** mostrar claramente fechas, aula, tipo de examen y mensajes de error.

