
# MÓDULO 8: ASIGNACIÓN DE AULAS

> **Equipo 5**  
> **Integrantes:** Jorge Uriel Vidal Morales, Melany Joana Toledo Escamilla, Alan Daniel Salas Gutierrez y Samuel Riveroll Vargas.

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

El **Módulo de Asignación de Aulas** administra y consulta la infraestructura escolar, sus capacidades y recursos, y coordina solicitudes y reservas de espacios para clases, exámenes y eventos. Su diseño contempla la detección de empalmes de horarios y la validación de aforo antes de asignar un aula o auditorio.

## 2. Objetivo y alcance

### Objetivo

Gestionar la infraestructura escolar (aulas y auditorios) y coordinar la asignación de espacios para clases regulares, exámenes y eventos especiales, garantizando su disponibilidad y evitando cruces de horarios.

### Alcance

Registro, modificación y baja de espacios; gestión de capacidades y recursos; consultas de catálogo y ocupación; solicitudes; asignación, modificación y cancelación de reservas. El módulo interactúa con Inscripciones, Calendario de Exámenes y Alumnos según el diagrama de contexto.

## 3. Requerimientos funcionales

1. **RF-01. Registro y administración de espacios:** El sistema deberá permitir al Administrador / Coordinador registrar, modificar y dar de baja aulas, auditorios y otros espacios institucionales, especificando su identificador, edificio, tipo de espacio, capacidad máxima y estado de disponibilidad.

2. **RF-02. Administración de recursos e instalaciones:** El sistema deberá permitir al Administrador / Coordinador registrar y actualizar los recursos disponibles en cada espacio, como proyectores, computadoras, mobiliario y otros equipos necesarios para las actividades académicas.

3. **RF-03. Detección de conflictos de horarios:** El sistema deberá verificar que un aula o espacio no se encuentre asignado a más de una clase, examen o evento durante un mismo intervalo de tiempo. En caso de detectar un traslape, deberá impedir la asignación e informar el conflicto.

4. **RF-04. Validación de aforo y capacidad:** El sistema deberá comprobar que la cantidad de personas previstas para una clase, examen o evento no exceda la capacidad máxima registrada para el espacio solicitado. Si se supera el aforo permitido, deberá rechazar la asignación e informar el motivo.

5. **RF-05. Consulta de aulas y recursos disponibles:** El sistema deberá permitir a los usuarios autorizados consultar el catálogo de aulas y espacios institucionales, mostrando su ubicación, capacidad, tipo de espacio, estado y recursos disponibles.

6. **RF-06. Consulta de horarios y asignaciones de espacios:** El sistema deberá permitir consultar los horarios de ocupación de aulas y auditorios, identificando los espacios disponibles y ocupados durante las fechas y horarios seleccionados.

7. **RF-07. Solicitud de espacios académicos:** El sistema deberá permitir al Profesor y al Administrador / Coordinador registrar solicitudes de espacios para clases, exámenes o eventos, indicando el tipo de actividad, fecha, horario, cantidad estimada de asistentes y recursos requeridos.

8. **RF-08. Asignación y confirmación de espacios:** El sistema deberá permitir al Administrador / Coordinador asignar un aula o espacio institucional a una actividad académica. Antes de confirmar la asignación, deberá verificar la disponibilidad, evitar traslapes y comprobar el cumplimiento de la capacidad máxima permitida.

9. **RF-09. Modificación y cancelación de asignaciones:** El sistema deberá permitir al Administrador / Coordinador modificar o cancelar asignaciones de espacios existentes. Las modificaciones deberán someterse nuevamente a las validaciones de disponibilidad y aforo. Cuando una asignación sea cancelada, el espacio deberá quedar disponible para nuevas reservas en el horario correspondiente.

## 4. Actores y tabla de permisos

### Actores

| Actor | Descripción |
|---|---|
| Administrador / Coordinador | Personal con autoridad para gestionar infraestructura, recursos y asignaciones. |
| Profesor | Personal docente que consulta espacios y solicita instalaciones para actividades académicas. |
| Alumno | Estudiante que consulta espacios y horarios disponibles según los casos de uso. |

### Tabla de permisos por actor

La matriz siguiente recoge **únicamente las asociaciones explícitas** del diagrama de casos de uso y los requerimientos funcionales. «Sí» indica que el caso de uso está permitido al actor; «No» indica que el caso no está asociado a ese actor en el diseño actual. No define permisos técnicos de autenticación.

| Operación | Administrador / Coordinador | Profesor | Alumno |
|---|:---:|:---:|:---:|
| Consultar espacios y recursos (UC01) | Sí | Sí | Sí |
| Consultar ocupación y horarios (UC02) | Sí | Sí | Sí |
| Solicitar espacios (UC03) | Sí | Sí | No |
| Registrar y administrar infraestructura (UC04 / RF-01) | Sí | No | No |
| Gestionar aforo y recursos (UC05) | Sí | No | No |
| Asignar y coordinar espacios (UC06) | Sí | No | No |
| Modificar o cancelar asignaciones (UC08) | Sí | No | No |

**UC07:** validación interna automática invocada desde la asignación y la modificación; no tiene un actor humano propio en el diagrama de casos de uso.

## 5. Diagramas de contexto

El archivo de contexto existente representa conjuntamente el **nivel 0 (contexto)** y una vista de **nivel 1 (contenedores/subsistemas)**. El nivel 0 muestra Administrador / Coordinador y módulos externos de Alumnos, Inscripciones y Calendario de Exámenes; el nivel 1 describe la aplicación web/móvil, los servicios de infraestructura, reservas, consulta y validación, la base de datos, la caché de horarios y la cola de eventos.

![Diagrama de contexto del Módulo 8](../docs/architecture/diagrams/nivel-0-contexto/n0-m8-aulas-contexto.png)

**Código fuente WSD:** [n0-m8-aulas-contexto.wsd](../docs/architecture/diagrams/nivel-0-contexto/n0-m8-aulas-contexto.wsd)

### Nivel 0

- **Administrador / Coordinador:** gestiona infraestructura y asignaciones.
- **Alumnos:** consulta datos del aula y aforo.
- **Inscripciones:** solicita espacios para clases regulares.
- **Calendario de Exámenes:** solicita aulas para evaluaciones.

### Nivel 1, incluido en el mismo archivo

Los servicios `infraSvc1`, `reserSvc1`, `consultaSvc1` y `validSvc1` distribuyen la gestión del inventario, reservas, consultas y comprobaciones de disponibilidad. Esta es una representación de diseño, no una afirmación de que los servicios ya estén implementados.

## 6. Diagrama de casos de uso

El Módulo 8 está definido mediante **ocho casos de uso** (UC01–UC08); UC07 realiza la validación automatizada incluida por UC06.

![Diagrama de casos de uso del Módulo 8](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-casos-uso.png)

**Código fuente WSD:** [n1-m8-aulas-casos-uso.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-casos-uso.wsd)

### Descripción de los casos de uso

- **UC01. Consultar aulas y recursos disponibles:** El alumno, el profesor y el administrador/coordinador consultan el catálogo de espacios, su ubicación, aforo, estado y recursos disponibles.
- **UC02. Consultar horarios y asignaciones de espacios:** Permite consultar la ocupación y los bloques disponibles de aulas y auditorios en fechas y horarios seleccionados.
- **UC03. Solicitar espacio para clases, exámenes o eventos:** El profesor o administrador/coordinador registra una solicitud con tipo de actividad, fecha, horario, asistentes previstos y recursos requeridos.
- **UC04. Registrar infraestructura (aulas y auditorios):** El administrador/coordinador registra espacios y valida sus datos, incluido el identificador y la capacidad; RF-01 también contempla modificarlos y darlos de baja.
- **UC05. Gestionar capacidad y recursos disponibles:** El administrador/coordinador modifica el aforo y el equipamiento que corresponde a un espacio.
- **UC06. Asignar y coordinar espacios:** El administrador/coordinador selecciona una solicitud, aula y horario; ejecuta UC07 antes de confirmar la asignación.
- **UC07. Validar disponibilidad (sin sobrecupos ni empalmes):** Proceso automatizado incluido en UC06, y requerido para modificar una reserva; comprueba traslapes de horario (RF-03) y aforo (RF-04), sin registrar asignaciones.
- **UC08. Modificar o cancelar asignación de espacio:** El administrador/coordinador modifica una reserva con nueva validación o la cancela para liberar el intervalo de ocupación.

## 7. Diagramas de actividades

Los diagramas describen el flujo y las decisiones de los ocho casos de uso. Se incluyen las imágenes y los archivos fuente almacenados en `nivel-1-modulos`.

### UC01. Consultar aulas y recursos disponibles

**Descripción:** El alumno, el profesor y el administrador/coordinador consultan el catálogo de espacios, su ubicación, aforo, estado y recursos disponibles.

![Actividad UC01 - Consultar aulas y recursos disponibles](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dac-cu01.png)

**Código fuente WSD:** [n1-m8-aulas-dac-cu01.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dac-cu01.wsd)

### UC02. Consultar horarios y asignaciones de espacios

**Descripción:** Permite consultar la ocupación y los bloques disponibles de aulas y auditorios en fechas y horarios seleccionados.

![Actividad UC02 - Consultar horarios y asignaciones de espacios](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dac-cu02.png)

**Código fuente WSD:** [n1-m8-aulas-dac-cu02.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dac-cu02.wsd)

### UC03. Solicitar espacio para clases, exámenes o eventos

**Descripción:** El profesor o administrador/coordinador registra una solicitud con tipo de actividad, fecha, horario, asistentes previstos y recursos requeridos.

![Actividad UC03 - Solicitar espacio para clases, exámenes o eventos](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dac-cu03.png)

**Código fuente WSD:** [n1-m8-aulas-dac-cu03.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dac-cu03.wsd)

### UC04. Registrar infraestructura (aulas y auditorios)

**Descripción:** El administrador/coordinador registra espacios y valida sus datos, incluido el identificador y la capacidad; RF-01 también contempla modificarlos y darlos de baja.

![Actividad UC04 - Registrar infraestructura (aulas y auditorios)](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dac-cu04.png)

**Código fuente WSD:** [n1-m8-aulas-dac-cu04.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dac-cu04.wsd)

### UC05. Gestionar capacidad y recursos disponibles

**Descripción:** El administrador/coordinador modifica el aforo y el equipamiento que corresponde a un espacio.

![Actividad UC05 - Gestionar capacidad y recursos disponibles](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dac-cu05.png)

**Código fuente WSD:** [n1-m8-aulas-dac-cu05.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dac-cu05.wsd)

### UC06. Asignar y coordinar espacios

**Descripción:** El administrador/coordinador selecciona una solicitud, aula y horario; ejecuta UC07 antes de confirmar la asignación.

![Actividad UC06 - Asignar y coordinar espacios](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dac-cu06.png)

**Código fuente WSD:** [n1-m8-aulas-dac-cu06.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dac-cu06.wsd)

### UC07. Validar disponibilidad (sin sobrecupos ni empalmes)

**Descripción:** Proceso automatizado incluido en UC06, y requerido para modificar una reserva; comprueba traslapes de horario (RF-03) y aforo (RF-04), sin registrar asignaciones.

![Actividad UC07 - Validar disponibilidad (sin sobrecupos ni empalmes)](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dac-cu07.png)

**Código fuente WSD:** [n1-m8-aulas-dac-cu07.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dac-cu07.wsd)

### UC08. Modificar o cancelar asignación de espacio

**Descripción:** El administrador/coordinador modifica una reserva con nueva validación o la cancela para liberar el intervalo de ocupación.

![Actividad UC08 - Modificar o cancelar asignación de espacio](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dac-cu08.png)

**Código fuente WSD:** [n1-m8-aulas-dac-cu08.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dac-cu08.wsd)

## 8. Diagramas de secuencia

Los ocho diagramas muestran el intercambio de mensajes entre los participantes de cada caso de uso. UC07 corresponde a la validación automatizada sin guardar reservas; UC08 comprende la modificación o cancelación de una asignación.

### UC01. Consultar aulas y recursos disponibles

**Descripción:** El alumno, el profesor y el administrador/coordinador consultan el catálogo de espacios, su ubicación, aforo, estado y recursos disponibles.

![Secuencia UC01 - Consultar aulas y recursos disponibles](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dse-cu01.png)

**Código fuente WSD:** [n1-m8-aulas-dse-cu01.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dse-cu01.wsd)

### UC02. Consultar horarios y asignaciones de espacios

**Descripción:** Permite consultar la ocupación y los bloques disponibles de aulas y auditorios en fechas y horarios seleccionados.

![Secuencia UC02 - Consultar horarios y asignaciones de espacios](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dse-cu02.png)

**Código fuente WSD:** [n1-m8-aulas-dse-cu02.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dse-cu02.wsd)

### UC03. Solicitar espacio para clases, exámenes o eventos

**Descripción:** El profesor o administrador/coordinador registra una solicitud con tipo de actividad, fecha, horario, asistentes previstos y recursos requeridos.

![Secuencia UC03 - Solicitar espacio para clases, exámenes o eventos](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dse-cu03.png)

**Código fuente WSD:** [n1-m8-aulas-dse-cu03.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dse-cu03.wsd)

### UC04. Registrar infraestructura (aulas y auditorios)

**Descripción:** El administrador/coordinador registra espacios y valida sus datos, incluido el identificador y la capacidad; RF-01 también contempla modificarlos y darlos de baja.

![Secuencia UC04 - Registrar infraestructura (aulas y auditorios)](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dse-cu04.png)

**Código fuente WSD:** [n1-m8-aulas-dse-cu04.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dse-cu04.wsd)

### UC05. Gestionar capacidad y recursos disponibles

**Descripción:** El administrador/coordinador modifica el aforo y el equipamiento que corresponde a un espacio.

![Secuencia UC05 - Gestionar capacidad y recursos disponibles](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dse-cu05.png)

**Código fuente WSD:** [n1-m8-aulas-dse-cu05.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dse-cu05.wsd)

### UC06. Asignar y coordinar espacios

**Descripción:** El administrador/coordinador selecciona una solicitud, aula y horario; ejecuta UC07 antes de confirmar la asignación.

![Secuencia UC06 - Asignar y coordinar espacios](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dse-cu06.png)

**Código fuente WSD:** [n1-m8-aulas-dse-cu06.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dse-cu06.wsd)

### UC07. Validar disponibilidad (sin sobrecupos ni empalmes)

**Descripción:** Proceso automatizado incluido en UC06, y requerido para modificar una reserva; comprueba traslapes de horario (RF-03) y aforo (RF-04), sin registrar asignaciones.

![Secuencia UC07 - Validar disponibilidad (sin sobrecupos ni empalmes)](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dse-cu07.png)

**Código fuente WSD:** [n1-m8-aulas-dse-cu07.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dse-cu07.wsd)

### UC08. Modificar o cancelar asignación de espacio

**Descripción:** El administrador/coordinador modifica una reserva con nueva validación o la cancela para liberar el intervalo de ocupación.

![Secuencia UC08 - Modificar o cancelar asignación de espacio](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dse-cu08.png)

**Código fuente WSD:** [n1-m8-aulas-dse-cu08.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dse-cu08.wsd)

## 9. Diagramas de componentes

Los ocho diagramas representan los componentes que participan en cada caso de uso. La integración de reservas, infraestructura, consultas, persistencia y validación se documenta según la responsabilidad correspondiente.

### UC01. Consultar aulas y recursos disponibles

**Descripción:** El alumno, el profesor y el administrador/coordinador consultan el catálogo de espacios, su ubicación, aforo, estado y recursos disponibles.

![Componentes UC01 - Consultar aulas y recursos disponibles](../docs/architecture/diagrams/nivel-2-especiales/n2-m8-aulas-dco-cu01.png)

**Código fuente WSD:** [n2-m8-aulas-dco-cu01.wsd](../docs/architecture/diagrams/nivel-2-especiales/n2-m8-aulas-dco-cu01.wsd)

### UC02. Consultar horarios y asignaciones de espacios

**Descripción:** Permite consultar la ocupación y los bloques disponibles de aulas y auditorios en fechas y horarios seleccionados.

![Componentes UC02 - Consultar horarios y asignaciones de espacios](../docs/architecture/diagrams/nivel-2-especiales/n2-m8-aulas-dco-cu02.png)

**Código fuente WSD:** [n2-m8-aulas-dco-cu02.wsd](../docs/architecture/diagrams/nivel-2-especiales/n2-m8-aulas-dco-cu02.wsd)

### UC03. Solicitar espacio para clases, exámenes o eventos

**Descripción:** El profesor o administrador/coordinador registra una solicitud con tipo de actividad, fecha, horario, asistentes previstos y recursos requeridos.

![Componentes UC03 - Solicitar espacio para clases, exámenes o eventos](../docs/architecture/diagrams/nivel-2-especiales/n2-m8-aulas-dco-cu03.png)

**Código fuente WSD:** [n2-m8-aulas-dco-cu03.wsd](../docs/architecture/diagrams/nivel-2-especiales/n2-m8-aulas-dco-cu03.wsd)

### UC04. Registrar infraestructura (aulas y auditorios)

**Descripción:** El administrador/coordinador registra espacios y valida sus datos, incluido el identificador y la capacidad; RF-01 también contempla modificarlos y darlos de baja.

![Componentes UC04 - Registrar infraestructura (aulas y auditorios)](../docs/architecture/diagrams/nivel-2-especiales/n2-m8-aulas-dco-cu04.png)

**Código fuente WSD:** [n2-m8-aulas-dco-cu04.wsd](../docs/architecture/diagrams/nivel-2-especiales/n2-m8-aulas-dco-cu04.wsd)

### UC05. Gestionar capacidad y recursos disponibles

**Descripción:** El administrador/coordinador modifica el aforo y el equipamiento que corresponde a un espacio.

![Componentes UC05 - Gestionar capacidad y recursos disponibles](../docs/architecture/diagrams/nivel-2-especiales/n2-m8-aulas-dco-cu05.png)

**Código fuente WSD:** [n2-m8-aulas-dco-cu05.wsd](../docs/architecture/diagrams/nivel-2-especiales/n2-m8-aulas-dco-cu05.wsd)

### UC06. Asignar y coordinar espacios

**Descripción:** El administrador/coordinador selecciona una solicitud, aula y horario; ejecuta UC07 antes de confirmar la asignación.

![Componentes UC06 - Asignar y coordinar espacios](../docs/architecture/diagrams/nivel-2-especiales/n2-m8-aulas-dco-cu06.png)

**Código fuente WSD:** [n2-m8-aulas-dco-cu06.wsd](../docs/architecture/diagrams/nivel-2-especiales/n2-m8-aulas-dco-cu06.wsd)

### UC07. Validar disponibilidad (sin sobrecupos ni empalmes)

**Descripción:** Proceso automatizado incluido en UC06, y requerido para modificar una reserva; comprueba traslapes de horario (RF-03) y aforo (RF-04), sin registrar asignaciones.

![Componentes UC07 - Validar disponibilidad (sin sobrecupos ni empalmes)](../docs/architecture/diagrams/nivel-2-especiales/n2-m8-aulas-dco-cu07.png)

**Código fuente WSD:** [n2-m8-aulas-dco-cu07.wsd](../docs/architecture/diagrams/nivel-2-especiales/n2-m8-aulas-dco-cu07.wsd)

### UC08. Modificar o cancelar asignación de espacio

**Descripción:** El administrador/coordinador modifica una reserva con nueva validación o la cancela para liberar el intervalo de ocupación.

![Componentes UC08 - Modificar o cancelar asignación de espacio](../docs/architecture/diagrams/nivel-2-especiales/n2-m8-aulas-dco-cu08.png)

**Código fuente WSD:** [n2-m8-aulas-dco-cu08.wsd](../docs/architecture/diagrams/nivel-2-especiales/n2-m8-aulas-dco-cu08.wsd)

## 10. Diagrama de clases

El diagrama de clases del Módulo 8 representa **Espacio**, **Recurso**, **RecursoEspacio** y **ReservaEspacio**, además de `GestorInfraestructura`, `ServicioConsulta`, `GestorReservas` y `ValidadorDisponibilidad`. Incluye referencias externas de usuario y actividad, que no duplican sus entidades completas. La reserva puede existir sin un espacio asignado mientras está solicitada o rechazada.

![Diagrama de clases del Módulo 8](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dcl.png)

**Código fuente WSD:** [n1-m8-aulas-dcl.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-dcl.wsd)

## 11. Diagramas de estados

### Ciclo de vida de la asignación o reserva

El diagrama documentado incluye los estados `Solicitada`, `ValidandoDisponibilidad`, `Rechazada`, `Asignada`, `Activa`, `Cancelada` y `Completada`. La transición hacia `Asignada` depende de la validación de horario y aforo. La modificación desde `Asignada` vuelve a `ValidandoDisponibilidad` y la cancelación libera el espacio.

![Estados de la reserva o asignación del Módulo 8](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-des-asignacion.png)

**Código fuente WSD:** [n1-m8-aulas-des-asignacion.wsd](../docs/architecture/diagrams/nivel-1-modulos/n1-m8-aulas-des-asignacion.wsd)

## 12. Modelo entidad-relación

El modelo distingue las entidades propias **ESPACIO**, **RECURSO**, **ESPACIO_RECURSO**, **RESERVA_ESPACIO** y **RESERVA_RECURSO**. También representa `USUARIO` y `ACTIVIDAD_ACADEMICA` como referencias externas, sin duplicar sus tablas.

![Modelo entidad-relación del Módulo 8](../docs/architecture/diagrams/nivel-2-especiales/n2-m8-aulas-der.png)

**Código fuente WSD:** [n2-m8-aulas-der.wsd](../docs/architecture/diagrams/nivel-2-especiales/n2-m8-aulas-der.wsd)

### Relaciones y cardinalidades

| Relación | Cardinalidad indicada | Significado |
|---|---|---|
| Espacio → EspacioRecurso | 1 a 0..N | Un espacio contiene registros de inventario. |
| Recurso → EspacioRecurso | 1 a 0..N | Un tipo de recurso puede asociarse con varios espacios. |
| Espacio → ReservaEspacio | 0..1 espacio por reserva | Una solicitud puede no tener un espacio asignado antes de confirmarse; un espacio admite varias reservas en distintos horarios. |
| ReservaEspacio → ReservaRecurso | 1 a 0..N | Una reserva puede especificar recursos requeridos. |
| Recurso → ReservaRecurso | 1 a 0..N | Un recurso puede ser solicitado en distintas reservas. |
| Usuario externo → ReservaEspacio | 1 a 0..N como solicitante | La identidad del solicitante es una referencia externa. |
| Actividad académica externa → ReservaEspacio | 0..1 por reserva | La actividad vinculada puede ser opcional en el modelo. |

## 13. Datos, metadatos y reglas

Este apartado sigue el formato de diccionario de datos usado en el Módulo 5, pero utiliza **campos y entidades efectivamente presentes en los diagramas de clases y entidad-relación del Módulo 8**. Los modelos son propuestas documentales, no tablas SQL ni servicios implementados.

### 13.1. Datos propios y referencias

| Entidad | Responsabilidad | Origen |
|---|---|---|
| `Espacio` / `ESPACIO` | Catálogo de aulas, auditorios y otros espacios | Módulo 8 |
| `Recurso` / `RECURSO` | Catálogo de equipamiento | Módulo 8 |
| `RecursoEspacio` / `ESPACIO_RECURSO` | Cantidad de recursos disponibles por espacio | Módulo 8 |
| `ReservaEspacio` / `RESERVA_ESPACIO` | Solicitud y asignación de espacio, fecha, horario, asistentes y estado | Módulo 8 |
| `RESERVA_RECURSO` | Recursos requeridos por reserva | Módulo 8 |
| `USUARIO` | Identidad de solicitante y responsable | Referencia a otro módulo |
| `ACTIVIDAD_ACADEMICA` | Actividad asociada a la reserva | Referencia a otro módulo |

### 13.2. Diccionario de datos

#### 13.2.1. `ESPACIO`

| Campo | Tipo indicado | Restricción documentada |
|---|---|---|
| `id_espacio` | UUID | Clave primaria (PK) |
| `identificador` | String | Único (UNIQUE) |
| `edificio` | String | Característica del espacio |
| `tipo` | TipoEspacio | Enum del diagrama de clases: Aula, Auditorio, Laboratorio u Otro |
| `capacidad_maxima` | Integer | Aforo máximo validado por RF-04 |
| `estado` | EstadoEspacio | Disponible, NoDisponible o Inactivo |

El diagrama de clases también incorpora el atributo `nombre: String` en `Espacio` y usa `clave: String` para el identificador.

#### 13.2.2. `RECURSO`

| Campo | Tipo indicado | Restricción documentada |
|---|---|---|
| `id_recurso` | UUID | Clave primaria (PK) |
| `nombre` | String | Nombre del recurso |
| `descripcion` | String | Opcional |

#### 13.2.3. `ESPACIO_RECURSO`

| Campo | Tipo indicado | Restricción documentada |
|---|---|---|
| `id_espacio` | UUID | Parte de clave compuesta; referencia a ESPACIO |
| `id_recurso` | UUID | Parte de clave compuesta; referencia a RECURSO |
| `cantidad_disponible` | Integer | No negativa |

#### 13.2.4. `RESERVA_ESPACIO`

| Campo | Tipo indicado | Restricción documentada |
|---|---|---|
| `id_reserva` | UUID | Clave primaria (PK) |
| `id_solicitante` | UUID | Referencia externa |
| `id_responsable` | UUID | Referencia externa opcional |
| `id_actividad` | UUID | Referencia externa opcional |
| `id_espacio` | UUID | Opcional hasta confirmar una asignación |
| `tipo_actividad` | TipoActividad | Tipo de actividad que motiva la reserva |
| `fecha` | Date | Fecha solicitada |
| `hora_inicio` | Time | Inicio del intervalo |
| `hora_fin` | Time | Fin del intervalo |
| `asistentes_previstos` | Integer | Validación de aforo RF-04 |
| `estado` | EstadoReserva | Solicitada, ValidandoDisponibilidad, Rechazada, Asignada, Activa, Cancelada o Completada |

#### 13.2.5. `RESERVA_RECURSO`

| Campo | Tipo indicado | Restricción documentada |
|---|---|---|
| `id_reserva` | UUID | Clave compuesta; referencia a RESERVA_ESPACIO |
| `id_recurso` | UUID | Clave compuesta; referencia a RECURSO |
| `cantidad_requerida` | Integer | Debe contrastarse con la cantidad disponible del espacio |

### 13.3. Metadatos y criterios de validación

| Elemento | Definición presente en el diseño |
|---|---|
| Identificadores | Las entidades propias emplean UUID en el diagrama ER. |
| Estado del espacio | Disponible, NoDisponible o Inactivo, según el diagrama de clases. |
| Estado de reserva | Los siete estados del diagrama de ciclo de vida de reservas. |
| Intervalo de ocupación | Fecha, hora de inicio y hora de fin de la reserva. |
| Procedencia externa | Referencias a USUARIO y ACTIVIDAD_ACADEMICA; no se duplican. |
| Recursos disponibles y solicitados | Cantidades modeladas en ESPACIO_RECURSO y RESERVA_RECURSO. |

### 13.4. Reglas de negocio

| ID | Regla basada en los requerimientos y diagramas | Casos de uso |
|---|---|---|
| RN-01 | Cada espacio registra identificador y características; el modelo ER establece que el identificador es único. | UC04 |
| RN-02 | El Administrador / Coordinador mantiene capacidad y recursos de los espacios. | UC04, UC05 |
| RN-03 | La disponibilidad debe impedir la asignación simultánea de un mismo espacio para horarios empalmados. | UC06, UC07, UC08 |
| RN-04 | Los asistentes previstos no pueden exceder el aforo del espacio. | UC06, UC07, UC08 |
| RN-05 | Registrar una solicitud no equivale a confirmar una asignación; `id_espacio` puede permanecer vacío antes de asignar. | UC03, UC06 |
| RN-06 | La confirmación de una asignación requiere validar disponibilidad y aforo. | UC06, UC07 |
| RN-07 | Al modificar la asignación se ejecutan nuevamente las validaciones. | UC08 |
| RN-08 | Cancelar una asignación libera el bloque de ocupación para futuras reservas. | UC08 |
| RN-09 | Las consultas muestran características y ocupación de los espacios. | UC01, UC02 |
| RN-10 | El modelo ER especifica cantidades de recursos disponibles y solicitados para una reserva. | UC05, UC06 |

### 13.5. Captura y permisos

La **tabla de permisos por actor** aparece en el apartado [4. Actores y tabla de permisos](#4-actores-y-tabla-de-permisos). Se limita a las asociaciones descritas en el caso de uso y los requerimientos, sin asumir funciones de autenticación adicionales.

## 14. Relación con otros módulos

Las dependencias siguientes se obtienen del diagrama de contexto y las responsabilidades del módulo. Son **interacciones de diseño**, no afirmaciones sobre APIs existentes.

| Módulo o actor relacionado | Información intercambiada | Responsabilidad de Aulas | Casos de uso vinculados |
|---|---|---|---|
| Alumnos | Ubicación del aula, consulta de espacio y aforo | Proporcionar datos de infraestructura y disponibilidad | UC01, UC02, UC07 |
| Inscripciones | Solicitud de espacio para clase regular | Comprobar aforo, asignar o rechazar una reserva | UC03, UC06, UC07 |
| Calendario de Exámenes | Solicitud de aula para evaluación | Confirmar o rechazar disponibilidad y coordinar reserva | UC03, UC06, UC07, UC08 |
| Administrador / Coordinador | Datos de espacios, equipamiento, solicitudes y asignaciones | Registrar, consultar, asignar, modificar o cancelar | UC01–UC06, UC08 |
| Profesor | Consulta y solicitud de espacios académicos | Presentar catálogo, horarios y registrar solicitudes | UC01–UC03 |
| Alumno | Consulta de aulas y ocupación | Mostrar información autorizada | UC01–UC02 |

## 15. Coherencia del diseño

- **Ocho casos de uso y nueve requerimientos funcionales:** no se requiere correspondencia de uno a uno; RF-03 y RF-04 se satisfacen conjuntamente mediante UC07.
- **UC06 y UC07:** asignar requiere ejecutar la validación; UC07 por sí mismo no guarda reservas.
- **UC08 y UC07:** modificar exige volver a validar; cancelar libera la ocupación sin crear una nueva reserva.
- **Estados y clases:** el objeto `ReservaEspacio` usa los mismos estados documentados en el diagrama de estados.
- **Modelo de datos:** `ReservaEspacio` representa solicitud y asignación; el espacio asociado puede faltar antes de la confirmación.
- **Integración:** usuarios y actividades académicas son referencias externas y no se duplican en el modelo ER.
- **Alcance documental:** los archivos muestran diseño UML; no acreditan implementación o ejecución de servicios.

## 16. Glosario y abreviaturas

| Término | Definición |
|---|---|
| AUL-TEO | Aula teórica: espacio físico destinado a clases. |
| AUD-CEN | Auditorio central: espacio destinado a conferencias o evaluaciones de mayor aforo. |
| CAP-AUL | Capacidad máxima del aula o aforo permitido. |
| Aforo | Cantidad máxima de asistentes permitidos en un espacio. |
| Empalme | Coincidencia de ocupaciones del mismo espacio en un intervalo de tiempo. |
| Solicitud de espacio | Petición de aula o auditorio pendiente de asignación. |
| ReservaEspacio | Entidad del Módulo 8 que registra solicitud, horario, asistentes y estado de asignación. |
| UML | Lenguaje Unificado de Modelado. |
| WSD | Archivo fuente PlantUML utilizado para los diagramas del proyecto. |

## 17. Requerimientos no funcionales

1. **RNF-01. Tiempo de respuesta en validaciones:** Garantizar que la verificación de disponibilidad e idoneidad del aula se realice en menos de 5 segundos durante el proceso de programación de horarios y exámenes.
