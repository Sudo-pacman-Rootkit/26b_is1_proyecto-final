# Módulo Periodo
> **Equipo 2: Módulo de Periodo**

## Resumen

El Módulo Periodo permite administrar los periodos escolares del Sistema de Control Escolar. Facilita el registro de nuevos periodos, su activación y finalización, así como la configuración de las ventanas de captura de notas. También permite consultar el periodo escolar activo y los periodos históricos, de acuerdo con las funciones de cada usuario.

## Objetivo y Alcance

**Objetivo:** Gestionar el ciclo de vida de los periodos escolares para mantener organizada la actividad académica y controlar los tiempos destinados a la captura de calificaciones.

**Alcance:** El módulo contempla el registro de nuevos periodos escolares, su activación, finalización, configuración de ventanas de captura de notas y consulta de periodos activos e históricos. Las operaciones de administración corresponden al Administrador, mientras que el Docente y el Alumno pueden consultar la información de los periodos.

## Requerimientos funcionales

- **RF-01. Registrar nuevo periodo:** El sistema debe permitir al Administrador registrar un nuevo periodo escolar.
- **RF-02. Activar periodo escolar:** El sistema debe permitir al Administrador activar un periodo previamente registrado.
- **RF-03. Consultar periodo activo e histórico:** El sistema debe permitir consultar el periodo escolar activo y los periodos anteriores.
- **RF-04. Finalizar periodo:** El sistema debe permitir al Administrador finalizar un periodo escolar.
- **RF-05. Gestionar ventanas de captura de notas:** El sistema debe permitir al Administrador configurar y gestionar los intervalos habilitados para la captura de calificaciones.
- **RF-06. Restringir operaciones por actor:** El sistema debe permitir las operaciones administrativas únicamente a los usuarios autorizados, mientras que el Docente y el Alumno podrán consultar los periodos según sus permisos.

## Actores

- **Administrador:** Registra nuevos periodos, activa y finaliza periodos escolares, gestiona las ventanas de captura de notas y consulta los periodos registrados.
- **Docente:** Consulta el periodo escolar activo y los periodos históricos disponibles.
- **Alumno:** Consulta el periodo escolar activo y los periodos históricos disponibles.

## Diagrama de casos de uso

El siguiente diagrama representa las funciones y los actores del Módulo Periodo, de acuerdo con el diseño proporcionado.

### Código fuente UML

**Código fuente:** [Diagrama de casos de uso](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-dcu.wsd)

### Imagen del diagrama

![Diagrama de Casos de Uso](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-dcu.png)

## Diagrama de Actividades

### CU-01: Registrar Nuevo PeriodoEscolar

**Código fuente:** [Diagrama de actividades CU-01](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-dac-cu01.wsd)

![Diagrama de actividad](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-dac-cu01.png)
### CU-02: Activar PeriodoEscolar
**Código fuente:** [Diagrama de actividades CU-02](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-dac-cu02.wsd)

![Diagrama de actividad](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-dac-cu02.png)
### CU-03: Consultar PeriodoEscolar Activo / Histórico
**Código fuente:** [Diagrama de actividades CU-03](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-dac-cu03.wsd)

![Diagrama de actividad](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-dac-cu03.png)
### CU-04: Finalizar PeriodoEscolar
**Código fuente:** [Diagrama de actividades CU-04](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-dac-cu04.wsd)

![Diagrama de actividad](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-dac-cu04.png)
### CU-05: Gestionar VentanaCaptura
**Código fuente:** [Diagrama de actividades CU-05](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-dac-cu05.wsd)

![Diagrama de actividad](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-dac-cu05.png)
### CU-06: Gestionar VentanaInscripcion
**Código fuente:** [Diagrama de actividades CU-06](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-dac-cu06.wsd)

![Diagrama de actividad](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-dac-cu06.png)

## Diagrama de secuencia

### CU-01: Registrar Nuevo PeriodoEscolar
**Código fuente:** [Diagrama de secuencia CU-01](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-dse-cu01.wsd)

![Diagrama de secuencia](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-dse-cu01.png)
### CU-02: Activar PeriodoEscolar
**Código fuente:** [Diagrama de secuencia CU-02](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-dse-cu02.wsd)

![Diagrama de secuencia](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-dse-cu02.png)
### CU-03: Consultar PeriodoEscolar Activo / Histórico
**Código fuente:** [Diagrama de secuencia CU-03](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-dse-cu03.wsd)

![Diagrama de secuencia](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-dse-cu03.png)
### CU-04: Finalizar PeriodoEscolar
**Código fuente:** [Diagrama de secuencia CU-04](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-dse-cu04.wsd)

![Diagrama de secuencia](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-dse-cu04.png)
### CU-05: Gestionar VentanaCaptura
**Código fuente:** [Diagrama de secuencia CU-05](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-dse-cu05.wsd)

![Diagrama de secuencia](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-dse-cu05.png)
### CU-06: Gestionar VentanaInscripcion
**Código fuente:** [Diagrama de secuencia CU-06](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-dse-cu06.wsd)

![Diagrama de secuencia](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-dse-cu06.png)


## Diagrama de estados

### Diagrama 1: Estados de ventana de Captura de calificaiones
**Código fuente:** [Diagrama de estado 01](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-des-ventana-captura.wsd)

![Diagrama de estados](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-des-ventana-captura.png)
### Diagrama 2: Estados de ventana de Inscripción
**Código fuente:** [Diagrama de estado 02](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-des-ventana-inscripcion.wsd)

![Diagrama de estados](../architecture/diagrams/nivel-1-modulos/n1-m10-periodos-escolares-des-ventana-inscripcion.png)
## Diagrama de clases
**Código fuente:** [Diagrama de clases](../architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dc.wsd)

![Diagrama de clases](../architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dc.png)

## Diagrama entidad relacion
**Código fuente:** [Diagrama de entidad relacion](../architecture/diagrams/nivel-1-modulos/n1_m10_periodo_der.wsd)

![Diagrama de entidad relacion](../architecture/diagrams/nivel-1-modulos/n1_m10_periodo_der.png)

## Tabla de permisos

| Actor | Permisos y Acciones Autorizadas |
| :--- | :--- |
| **Control Escolar** | • Registrar nuevos `PeriodoEscolar` (inician en estado `PLANIFICADO`).<br>• Activar un `PeriodoEscolar` (garantizando que solo exista uno `ACTIVO` a la vez).<br>• Consultar el `PeriodoEscolar` activo y el historial de periodos finalizados.<br>• Finalizar un `PeriodoEscolar` (pasarlo a `FINALIZADO` cuando no existan ventanas abiertas ni procesos pendientes).<br>• Crear, modificar y cerrar `VentanaCaptura` (por `TipoExamen`) y `VentanaInscripcion` (por `ModalidadInscripcion`). |
| **Profesor** | • Consultar el `PeriodoEscolar` activo y los periodos históricos.<br>• Consultar las fechas y el estado (`PROGRAMADA`, `HABILITADA`, `CERRADA`) de `VentanaCaptura` para registrar calificaciones en el módulo correspondiente. |
| **Alumno** | • Consultar el `PeriodoEscolar` activo y los periodos históricos.<br>• Consultar las fechas y el estado (`PROGRAMADA`, `HABILITADA`, `CERRADA`) de `VentanaInscripcion` para conocer sus plazos de inscripción. |
## Glosario y Abreviaturas

| Término | Definición |
| :--- | :--- |
| **PeriodoEscolar** | Intervalo académico definido por fechas de inicio y fin (`DATE`) en el que se desarrollan las actividades escolares de un ciclo lectivo (no debe confundirse con el semestre sugerido de una asignatura). |
| **TipoPeriodo** | Clasificación del `PeriodoEscolar` (`REGULAR` o `INTERSEMESTRAL`) que permite aplicar reglas de no traslape entre periodos ordinarios y distinguir cursos intersemestrales. |
| **EstadoPeriodo** | Estado del ciclo de vida de un `PeriodoEscolar`: `PLANIFICADO` (registrado sin iniciar operación), `ACTIVO` (vigente; solo uno a la vez) o `FINALIZADO` (cerrado y de consulta histórica). |
| **PeriodoEscolar activo** | `PeriodoEscolar` en estado `ACTIVO` y vigente en el sistema; consultado por módulos como Inscripciones, Calendario de Exámenes y Registro de Calificaciones. |
| **PeriodoEscolar planificado** | `PeriodoEscolar` en estado `PLANIFICADO` que ya cuenta con fechas y configuración inicial, pero aún no ha sido activado. |
| **PeriodoEscolar histórico (finalizado)** | `PeriodoEscolar` en estado `FINALIZADO` cuyos procesos cerraron y que se conserva en modo consulta para historial académico. |
| **VentanaCaptura** | Intervalo de tiempo (`DATETIME`) configurado dentro de un `PeriodoEscolar` durante el cual los `Profesor`es autorizados pueden registrar calificaciones de un `TipoExamen`. |
| **VentanaInscripcion** | Intervalo de tiempo (`DATETIME`) independiente configurado dentro de un `PeriodoEscolar` durante el cual los `Alumno`s pueden realizar inscripciones según su `ModalidadInscripcion`. |
| **EstadoVentana** | Estado de vigencia temporal de una `VentanaCaptura` o `VentanaInscripcion`: `PROGRAMADA` (aún no inicia), `HABILITADA` (dentro de su plazo) o `CERRADA` (concluyó su plazo programado). |
| **TipoExamen** | Entidad de catálogo externo que clasifica el tipo de evaluación para el cual se habilita una `VentanaCaptura`, identificada por su clave y nombre (`EX-PAR`: Examen parcial, `EX-ORD`: Examen ordinario, `EX-EXT`: Examen extraordinario, `EX-TS`: Examen a título de suficiencia). |
| **ModalidadInscripcion** | Tipo de proceso de inscripción habilitado dentro de una `VentanaInscripcion`, alineado con el tipo de evaluación académica: `ORDINARIA` (inscripción regular al curso), `EXTRAORDINARIA` (inscripción a examen extraordinario) o `TITULO_SUFICIENCIA` (inscripción a examen a título de suficiencia). |
| **Bloqueo de cierre** | Restricción del sistema que impide pasar un `PeriodoEscolar` a `FINALIZADO` mientras existan ventanas abiertas o procesos/actas pendientes en otros módulos. |
| **Control Escolar** | Rol administrativo responsable de registrar, activar y finalizar cada `PeriodoEscolar`, así como de gestionar `VentanaCaptura` y `VentanaInscripcion`. |
| **Profesor** | Actor académico con permisos para consultar el `PeriodoEscolar` y registrar calificaciones dentro de una `VentanaCaptura` habilitada. |
| **Alumno** | Actor académico con permisos para consultar el `PeriodoEscolar` y realizar inscripciones dentro de una `VentanaInscripcion` habilitada. |
| **RF** | Requerimiento funcional; operación o comportamiento esperado del sistema o módulo. |
| **RNF** | Requerimiento no funcional; restricción, regla de negocio o criterio de calidad (como unicidad de clave, no traslape o control de estados). |

## Requerimientos no funcionales

- **RNF-01. Seguridad:** Las funciones administrativas deben estar disponibles únicamente para usuarios con los permisos correspondientes.
- **RNF-02. Integridad de la información:** El sistema debe validar los datos de cada periodo antes de guardarlos.
- **RNF-03. Consistencia temporal:** Las fechas de inicio y término de un periodo deben ser válidas y coherentes.
- **RNF-04. Control de captura:** El sistema debe respetar las ventanas de captura de notas configuradas para el periodo.
- **RNF-05. Usabilidad:** La interfaz debe presentar claramente el periodo activo y los periodos históricos disponibles para consulta.
- **RNF-06. Disponibilidad de consulta:** La información de los periodos debe poder consultarse cuando el sistema esté disponible y el usuario cuente con los permisos necesarios.

## Referencias

- Diagrama de casos de uso del Módulo Periodo proporcionado para el proyecto.
- Especificaciones y reglas de operación del Sistema de Control Escolar.



