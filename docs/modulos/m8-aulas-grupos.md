
# Módulo 8: Asignación de Aulas

> **Equipo 5**  
> **Integrantes:** Jorge Uriel Vidal Morales, Melany Joana Toledo Escamilla, Alan Daniel Salas Gutierrez y Samuel Riveroll Vargas.

## Resumen

El **Módulo de Asignación de Aulas** es fundamental para el control, administración y optimización de los espacios físicos y virtuales de la institución educativa. Su objetivo principal es gestionar la infraestructura escolar (aulas y auditorios), registrar su capacidad y recursos disponibles, y coordinar la asignación de espacios para clases regulares, exámenes y eventos especiales, garantizando que no existan sobrecupos ni empalmes de horarios.

## Objetivo y Alcance

### Objetivo

Gestionar la infraestructura escolar (aulas y auditorios) y coordinar la asignación de espacios para clases regulares, exámenes y eventos especiales, garantizando la disponibilidad de espacios y evitando cruces de horarios para la comunidad estudiantil y docente.

### Alcance

Control, administración y optimización de los espacios físicos y virtuales de la institución educativa, registrando su capacidad y recursos disponibles para clases, exámenes y eventos.

## Requerimientos funcionales

**RF-01. Registro y administración de espacios**

El sistema deberá permitir al Administrador / Coordinador registrar, modificar y dar de baja aulas, auditorios y otros espacios institucionales, especificando su identificador, edificio, tipo de espacio, capacidad máxima y estado de disponibilidad.

**RF-02. Administración de recursos e instalaciones**

El sistema deberá permitir al Administrador / Coordinador registrar y actualizar los recursos disponibles en cada espacio, como proyectores, computadoras, mobiliario y otros equipos necesarios para las actividades académicas.

**RF-03. Detección de conflictos de horarios**

El sistema deberá verificar que un aula o espacio no se encuentre asignado a más de una clase, examen o evento durante un mismo intervalo de tiempo. En caso de detectar un traslape, deberá impedir la asignación e informar el conflicto.

**RF-04. Validación de aforo y capacidad**

El sistema deberá comprobar que la cantidad de personas previstas para una clase, examen o evento no exceda la capacidad máxima registrada para el espacio solicitado. Si se supera el aforo permitido, deberá rechazar la asignación e informar el motivo.

**RF-05. Consulta de aulas y recursos disponibles**

El sistema deberá permitir a los usuarios autorizados consultar el catálogo de aulas y espacios institucionales, mostrando su ubicación, capacidad, tipo de espacio, estado y recursos disponibles.

**RF-06. Consulta de horarios y asignaciones de espacios**

El sistema deberá permitir consultar los horarios de ocupación de aulas y auditorios, identificando los espacios disponibles y ocupados durante las fechas y horarios seleccionados.

**RF-07. Solicitud de espacios académicos**

El sistema deberá permitir al Profesor y al Administrador / Coordinador registrar solicitudes de espacios para clases, exámenes o eventos, indicando el tipo de actividad, fecha, horario, cantidad estimada de asistentes y recursos requeridos.

**RF-08. Asignación y confirmación de espacios**

El sistema deberá permitir al Administrador / Coordinador asignar un aula o espacio institucional a una actividad académica. Antes de confirmar la asignación, deberá verificar la disponibilidad, evitar traslapes y comprobar el cumplimiento de la capacidad máxima permitida.

**RF-09. Modificación y cancelación de asignaciones**

El sistema deberá permitir al Administrador / Coordinador modificar o cancelar asignaciones de espacios existentes. Las modificaciones deberán someterse nuevamente a las validaciones de disponibilidad y aforo. Cuando una asignación sea cancelada, el espacio deberá quedar disponible para nuevas reservas en el horario correspondiente.

## Actores

| Actor | Descripción |
|---|---|
| Administrador / Coordinador | Personal de la institución educativa con autoridad administrativa y académica sobre la gestión de infraestructura y organización de espacios escolares. |
| Profesor | Personal docente de la institución educativa que participa en actividades académicas y hace uso de los espacios destinados a la enseñanza y evaluación. |
| Alumno | Estudiante inscrito en la institución educativa que utiliza los espacios escolares para asistir a clases, evaluaciones y otras actividades académicas. |

## Diagrama de casos de uso

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle

actor Alumno
actor Profesor
actor "Administrador / Coordinador" as Admin

rectangle "MÓDULO DE ASIGNACIÓN DE AULAS" {
  usecase "Consultar aulas y recursos\ndisponibles" as CU-01
  usecase "Consultar horarios y\nasignaciones de espacios" as CU-02
  usecase "Solicitar espacio para clases,\nexámenes o eventos" as CU-03
  usecase "Registrar infraestructura\n(aulas y auditorios)" as CU-04
  usecase "Gestionar capacidad y\nrecursos disponibles" as CU-05
  usecase "Asignar y coordinar\nespacios" as CU-06
  usecase "Validar disponibilidad\n(sin sobrecupos ni empalmes)" as CU-07
  usecase "Modificar o cancelar\nasignación de espacio" as CU-08

  CU-06 ..> CU-07 : <<include>>
}

Alumno --> CU-01
Alumno --> CU-02
Profesor --> CU-01
Profesor --> CU-02
Profesor --> CU-03
Admin --> CU-01
Admin --> CU-02
Admin --> CU-03
Admin --> CU-04
Admin --> CU-05
Admin --> CU-06
Admin --> CU-08
@enduml
```

![Diagrama de casos de uso del Módulo 8: Aulas](../architecture/diagrams/nivel-1-modulos/n1-m8-aulas-grupos-dcu.png)

### Descripción de los casos de uso

- **CU-01: Consultar aulas y recursos disponibles:** Permite a alumnos, profesores y administradores filtrar y visualizar el catálogo de aulas activas junto con su equipamiento instalado.
- **CU-02: Consultar horarios y asignaciones de espacios:** Muestra la cuadrícula de ocupación por día y hora para verificar qué espacios están reservados o libres.
- **CU-03: Solicitar espacio para clases, exámenes o eventos:** Permite a docentes y coordinadores enviar una solicitud indicando fecha, horario, aforo y tipo de actividad.
- **CU-04: Registrar infraestructura (aulas y auditorios):** Utilizado por la administración para dar de alta, modificar datos o retirar recintos del inventario escolar.
- **CU-05: Gestionar capacidad y recursos disponibles:** Actualiza el aforo máximo permitido e inventario de instalaciones (tecnología y mobiliario) asociadas a un aula.
- **CU-06: Asignar y coordinar espacios:** Vincula un grupo o evento a un aula específica en un bloque de tiempo determinado.
- **CU-07: Validar disponibilidad (sin sobrecupos ni empalmes) `<<include>>`:** Proceso automatizado que verifica en tiempo real que el aula esté libre y que los inscritos no superen la capacidad máxima.
- **CU-08: Modificar o cancelar asignación de espacio:** Permite ajustar los parámetros de una reserva existente o liberar el aula para dejarla disponible nuevamente.

## Diagrama de estados

Los dos diagramas siguientes describen objetos diferentes dentro del Módulo 8. Los estados específicos constituyen una propuesta de modelado que debe validarse con las reglas del equipo.

### Estados de la solicitud de espacio

Representa el ciclo de vida de una solicitud iniciada por un profesor o por el Administrador / Coordinador. Se verifica la disponibilidad del espacio y el aforo antes de aprobarla o rechazarla. Una solicitud aprobada puede generar una asignación de aula.

**Código fuente:** [e5_m8_aulas_estados_solicitud.uml](../architecture/diagrams/nivel-1-modulos/n1-m8-aulas-grupos-des-solicitud.wsd)

![Diagrama de estados de una solicitud de espacio del Módulo 8](../architecture/diagrams/nivel-1-modulos/n1-m8-aulas-grupos-des-solicitud.png)

### Estados de la asignación de aula

Representa una reserva ya aprobada que puede programarse, modificarse, entrar en uso, finalizar o cancelarse. Cuando se modifica la asignación, se comprueban nuevamente la disponibilidad del aula y la capacidad antes de guardar los cambios.

**Código fuente:** [e5_m8_aulas_estados_asignacion.uml](../architecture/diagrams/nivel-1-modulos/n1-m8-aulas-grupos-des-asignacion.wsd)

![Diagrama de estados de una asignación de aula del Módulo 8](../architecture/diagrams/nivel-1-modulos/n1-m8-aulas-grupos-des-asignacion.png)

## Glosario y Abreviaturas

| Abreviatura / Término | Definición |
| :--- | :--- |
| **AUL-TEO** | Aula Teórica: Espacio físico destinado a clases magistrales o teóricas. |
| **AUD-CEN** | Auditorio Central: Espacio de alta capacidad para conferencias o evaluaciones masivas. |
| **CAP-AUL** | Capacidad del Aula: Límite máximo de alumnos permitidos por normativa de espacio/aforo. |

## Requerimientos No funcionales

1. **RNF-01 Tiempo de Respuesta en Validaciones:** Garantizar que la verificación de disponibilidad e idoneidad del aula se realice en menos de 5 segundos durante el proceso de programación de horarios y exámenes.

## Diagramas de Contexto (Nivel 0 y Nivel 1)

```plantuml
@startuml Modulo8_Aulas_Completo
title Módulo 8: Asignación de Aulas (Nivel 0 y Nivel 1)

skinparam defaultTextAlignment center
skinparam packageStyle rectangle
skinparam shadowing false

package "Nivel 0 (Contexto)" {
    rectangle "Módulo de Alumnos" as modAlumnos0
    rectangle "Módulo Calendario de Exámenes" as modExamenes0
    rectangle "Módulo de Inscripciones" as modInscripciones0
    rectangle "Administrador / Coordinador" as admin0

    storage "Sistema de Gestión y\nAsignación de Aulas" as sistema0

    admin0 --> sistema0 : Gestión de infraestructura y asignaciones
    modAlumnos0 --> sistema0 : Consulta aula de horario / Valida aforo para cambio de grupo
    modExamenes0 --> sistema0 : Solicitud de aula para evaluación
    modInscripciones0 --> sistema0 : Solicitud de aula para clase regular

    sistema0 --> modAlumnos0 : Detalle de espacio y confirmación de cupo
    sistema0 --> modExamenes0 : Confirmación / Rechazo de aula libre
    sistema0 --> modInscripciones0 : Confirmación / Rechazo de aula libre
}

package "Nivel 1 (Contenedores / Subsistemas)" {
    rectangle "Administrador / Coordinador" as admin1
    rectangle "Profesor / Alumno" as user1

    rectangle "Módulo de Alumnos" as modAlumnos1
    rectangle "Módulo Calendario de Exámenes" as modExamenes1
    rectangle "Módulo de Inscripciones" as modInscripciones1

    rectangle "Aplicación Web / Móvil\n(Front-End)" as app1

    package "API Backend (Servicios de Aulas)" {
        storage "Servicio de Gestión\nde Infraestructura" as infraSvc1
        storage "Servicio de Asignación\ny Reservas" as reserSvc1
        storage "Servicio de Consulta\nde Espacios" as consultaSvc1
        storage "Validador de Disponibilidad\ny Aforo" as validSvc1
    }

    database "Cache de Horarios" as cache1
    database "Base de Datos de Infraestructura" as db1
    queue "Cola de Eventos" as queue1

    storage "Servicio de Notificaciones" as notifSvc1

    ' Conexiones de Actores e Interfaces
    admin1 --> app1 : HTTP/S
    user1 --> app1 : HTTP/S

    app1 --> infraSvc1 : HTTP/REST
    app1 --> reserSvc1 : HTTP/REST
    app1 --> consultaSvc1 : HTTP/REST

    ' Integración de Módulos Externos hacia el Backend
    modAlumnos1 --> consultaSvc1 : HTTP/REST (Consulta aula / aforo)
    modExamenes1 --> reserSvc1 : HTTP/REST (Reserva examen)
    modInscripciones1 --> reserSvc1 : HTTP/REST (Reserva clase regular)

    ' Lógica interna del Backend y Persistencia
    reserSvc1 --> validSvc1
    infraSvc1 --> db1
    reserSvc1 --> db1
    consultaSvc1 --> cache1
    consultaSvc1 --> db1

    ' Procesamiento Asíncrono
    reserSvc1 --> queue1
    queue1 --> notifSvc1
}
@enduml
```

![Diagramas de contexto (Nivel 0 y Nivel 1) del Módulo 8: Aulas](../../modulos/resources/imgs/m8_Aulas_contexto.png)

### Descripción del diagrama de nivel 0 (Contexto)

- **Administrador / Coordinador:** Interactúa con el sistema registrando la infraestructura física, definiendo aforos y gestionando directamente las asignaciones manuales o correcciones.
- **Módulo de Alumnos:** Envía peticiones de consulta sobre la ubicación física del aula para su horario o verifica la disponibilidad de aforo en caso de solicitudes de cambio de grupo.
- **Módulo Calendario de Exámenes:** Emite solicitudes de reserva de espacios (aulas o auditorios) para la aplicación de evaluaciones parciales, ordinarias, extraordinarias y de título.
- **Módulo de Inscripciones:** Solicita la asignación e idoneidad de espacios físicos para el catálogo de clases regulares del periodo académico.

### Descripción del diagrama de nivel 1 (Contenedores / Subsistemas)

#### Capa de Presentación

- **Front-End:** Interfaz web/móvil para que administradores, docentes y alumnos gestionen y consulten espacios mediante llamadas HTTP/S seguras.

#### Servicios Backend

- **Servicios de Infraestructura (infraSvc1):** Administra el catálogo de recintos, capacidad máxima, edificios e inventarios de equipamiento (tecnología, proyectores).
- **Servicio de Asignación y Reservas (reserSvc1):** Procesa y coordina las solicitudes de espacio recibidas tanto desde el Front-End como desde los módulos externos (Inscripciones y Exámenes).
- **Validador de Disponibilidad y Aforo (validSvc1):** Subcomponente especializado que efectúa en tiempo real las comprobaciones algorítmicas de ocupación de horario y validación de aforo antes de confirmar cualquier reserva.
- **Servicio de Consulta de Espacios (consultaSvc1):** Atiende las búsquedas de horarios y aulas aprovechando la capa de *Caché de Horarios* para asegurar respuestas de alta velocidad.

#### Infraestructura de Soporte

- **Procesamiento Asíncrono y Eventos:** Emplea una *Cola de Eventos* para desacoplar el envío de notificaciones hacia los usuarios u otros subsistemas al confirmarse un cambio o asignación de espacio.

## Diagramas de secuencia

| Caso | Imagen | Fuente PlantUML |
|---|---|---|
| CU-01 | [Abrir diagrama](../architecture/diagrams/nivel-1-modulos/n1-m8-aulas-grupos-dse-cu01.png) | [Abrir fuente](../architecture/diagrams/nivel-1-modulos/n1-m8-aulas-grupos-dse-cu01.wsd) |
| CU-02 | [Abrir diagrama](../architecture/diagrams/nivel-1-modulos/n1-m8-aulas-grupos-dse-cu02.png) | [Abrir fuente](../architecture/diagrams/nivel-1-modulos/n1-m8-aulas-grupos-dse-cu02.wsd) |
| CU-03 | [Abrir diagrama](../architecture/diagrams/nivel-1-modulos/n1-m8-aulas-grupos-dse-cu03.png) | [Abrir fuente](../architecture/diagrams/nivel-1-modulos/n1-m8-aulas-grupos-dse-cu03.wsd) |
| CU-04 | [Abrir diagrama](../architecture/diagrams/nivel-1-modulos/n1-m8-aulas-grupos-dse-cu04.png) | [Abrir fuente](../architecture/diagrams/nivel-1-modulos/n1-m8-aulas-grupos-dse-cu04.wsd) |
| CU-05 | [Abrir diagrama](../architecture/diagrams/nivel-1-modulos/n1-m8-aulas-grupos-dse-cu05.png) | [Abrir fuente](../architecture/diagrams/nivel-1-modulos/n1-m8-aulas-grupos-dse-cu05.wsd) |
| CU-06 | [Abrir diagrama](../architecture/diagrams/nivel-1-modulos/n1-m8-aulas-grupos-dse-cu06.png) | [Abrir fuente](../architecture/diagrams/nivel-1-modulos/n1-m8-aulas-grupos-dse-cu06.wsd) |
| CU-07 | [Abrir diagrama](../architecture/diagrams/nivel-1-modulos/n1-m8-aulas-grupos-dse-cu07.png) | [Abrir fuente](../architecture/diagrams/nivel-1-modulos/n1-m8-aulas-grupos-dse-cu07.wsd) |
