# Módulo Periodo
> **Equipo 2: Módulo de Periodo**

## Resumen

El Módulo Periodo permite administrar los periodos escolares del Sistema de Control Escolar. Facilita el registro de nuevos periodos, su activación y finalización, así como la configuración de las ventanas de captura de notas. También permite consultar el periodo escolar activo y los periodos históricos, de acuerdo con las funciones de cada usuario.

## Objetivo y Alcance

**Objetivo:** Gestionar el ciclo de vida de los periodos escolares para mantener organizada la actividad académica y controlar los tiempos destinados a la captura de calificaciones.

**Alcance:** El módulo contempla el registro de nuevos periodos escolares, su activación, finalización, configuración de ventanas de captura de notas y consulta de periodos activos e históricos. Las operaciones de administración corresponden al Administrador, mientras que el Docente y el Alumno pueden consultar la información de los periodos.

## Requerimientos funcionales

- **RF01. Registrar nuevo periodo:** El sistema debe permitir al Administrador registrar un nuevo periodo escolar.
- **RF02. Activar periodo escolar:** El sistema debe permitir al Administrador activar un periodo previamente registrado.
- **RF03. Consultar periodo activo e histórico:** El sistema debe permitir consultar el periodo escolar activo y los periodos anteriores.
- **RF04. Finalizar periodo:** El sistema debe permitir al Administrador finalizar un periodo escolar.
- **RF05. Gestionar ventanas de captura de notas:** El sistema debe permitir al Administrador configurar y gestionar los intervalos habilitados para la captura de calificaciones.
- **RF06. Restringir operaciones por actor:** El sistema debe permitir las operaciones administrativas únicamente a los usuarios autorizados, mientras que el Docente y el Alumno podrán consultar los periodos según sus permisos.

## Actores

- **Administrador:** Registra nuevos periodos, activa y finaliza periodos escolares, gestiona las ventanas de captura de notas y consulta los periodos registrados.
- **Docente:** Consulta el periodo escolar activo y los periodos históricos disponibles.
- **Alumno:** Consulta el periodo escolar activo y los periodos históricos disponibles.

## Diagrama de casos de uso

El siguiente diagrama representa las funciones y los actores del Módulo Periodo, de acuerdo con el diseño proporcionado.

### Código fuente UML

**Código fuente:** [Diagrama de casos de uso](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dcu.wsd)

### Imagen del diagrama

![Diagrama de Casos de Uso](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dcu.png)

## Diagrama de Actividades

### UC01: Registrar Nuevo PeriodoEscolar

**Código fuente:** [Diagrama de actividades UC01](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dac_cu01.wsd)

![Diagrama de actividad](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dac_cu01.png)
### UC02: Activar PeriodoEscolar
**Código fuente:** [Diagrama de actividades UC02](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dac_cu02.wsd)

![Diagrama de actividad](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dac_cu02.png)
### UC03: Consultar PeriodoEscolar Activo / Histórico
**Código fuente:** [Diagrama de actividades UC03](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dac_cu03.wsd)

![Diagrama de actividad](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dac_cu03.png)
### UC04: Finalizar PeriodoEscolar
**Código fuente:** [Diagrama de actividades UC04](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dac_cu04.wsd)

![Diagrama de actividad](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dac_cu04.png)
### UC05: Gestionar VentanaCaptura
**Código fuente:** [Diagrama de actividades UC05](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dac_cu05.wsd)

![Diagrama de actividad](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dac_cu05.png)
### UC06: Gestionar VentanaInscripcion
**Código fuente:** [Diagrama de actividades UC06](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dac_cu06.wsd)

![Diagrama de actividad](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dac_cu06.png)

## Diagrama de secuencia

### UC01: Registrar Nuevo PeriodoEscolar
**Código fuente:** [Diagrama de secuencia UC01](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dse_cu01.wsd)

![Diagrama de secuencia](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dse_cu01.png)
### UC02: Activar PeriodoEscolar
**Código fuente:** [Diagrama de secuencia UC02](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dse_cu02.wsd)

![Diagrama de secuencia](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dse_cu02.png)
### UC03: Consultar PeriodoEscolar Activo / Histórico
**Código fuente:** [Diagrama de secuencia UC03](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dse_cu03.wsd)

![Diagrama de secuencia](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dse_cu03.png)
### UC04: Finalizar PeriodoEscolar
**Código fuente:** [Diagrama de secuencia UC04](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dse_cu04.wsd)

![Diagrama de secuencia](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dse_cu04.png)
### UC05: Gestionar VentanaCaptura
**Código fuente:** [Diagrama de secuencia UC05](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dse_cu05.wsd)

![Diagrama de secuencia](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dse_cu05.png)
### UC06: Gestionar VentanaInscripcion
**Código fuente:** [Diagrama de secuencia UC06](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dse_cu06.wsd)

![Diagrama de secuencia](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_dse_cu06.png)


## Diagrama de estados

### Diagrama 1: Estados de ventana de Captura de calificaiones
**Código fuente:** [Diagrama de estado 01](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_des_01.wsd)

![Diagrama de estados](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_des_01.png)
### Diagrama 2: Estados de ventana de Inscripción
**Código fuente:** [Diagrama de estado 02](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_des_02.wsd)

![Diagrama de estados](../docs/architecture/diagrams/nivel-1-modulos/n1_m10_periodo_des_02.png)
## Diagrama de clases

{codigo fuente uml, coloca un link que haga referencia al archvio que contiene el codigo fuente}

{imagen visible}
## Glosario y Abreviaturas

| Término | Definición |
| :--- | :--- |
| **PeriodoEscolar** | Intervalo académico definido por fechas de inicio y fin en el que se desarrollan las actividades escolares de un ciclo lectivo (no debe confundirse con el semestre sugerido de una asignatura). |
| **PeriodoEscolar activo** | `PeriodoEscolar` habilitado como vigente dentro del sistema; solo puede existir uno activo a la vez para operar inscripciones, evaluaciones y captura de calificaciones. |
| **PeriodoEscolar planificado** | `PeriodoEscolar` registrado en el sistema con sus fechas generales, pero que aún no ha sido activado ni iniciado operativamente. |
| **PeriodoEscolar histórico (finalizado)** | `PeriodoEscolar` concluido y cerrado cuyas ventanas operativas están bloqueadas y que se conserva en el sistema únicamente para consulta académica. |
| **VentanaCaptura** | Intervalo de tiempo configurado dentro de un `PeriodoEscolar` durante el cual se permite a los profesores registrar o capturar calificaciones de un tipo de evaluación. |
| **VentanaInscripcion** | Intervalo de tiempo independiente configurado dentro de un `PeriodoEscolar` durante el cual los alumnos pueden realizar su proceso de inscripción o reinscripción a asignaturas. |
| **Control Escolar** | Rol administrativo responsable de registrar, configurar, activar y finalizar cada `PeriodoEscolar`, así como de administrar sus `VentanaCaptura` y `VentanaInscripcion`. |
| **Profesor** | Actor académico con permisos para consultar el `PeriodoEscolar` activo o histórico y consultar las fechas vigentes de `VentanaCaptura`. |
| **Alumno** | Actor académico con permisos para consultar el `PeriodoEscolar` vigente o histórico y conocer los plazos de `VentanaInscripcion`. |
| **UML** | Lenguaje Unificado de Modelado (*Unified Modeling Language*), estándar utilizado para especificar y visualizar los diagramas de casos de uso, contexto, secuencia y actividad del módulo. |
| **RF** | Requerimiento funcional; especificación de una operación o comportamiento que el módulo debe ejecutar (como registrar, activar o finalizar un `PeriodoEscolar`). |
| **RNF** | Requerimiento no funcional; criterio de calidad, restricción o regla técnica del sistema (como unicidad de clave, no traslape de fechas o control de concurrencia en periodos activos). |

## Requerimientos no funcionales

- **RNF01. Seguridad:** Las funciones administrativas deben estar disponibles únicamente para usuarios con los permisos correspondientes.
- **RNF02. Integridad de la información:** El sistema debe validar los datos de cada periodo antes de guardarlos.
- **RNF03. Consistencia temporal:** Las fechas de inicio y término de un periodo deben ser válidas y coherentes.
- **RNF04. Control de captura:** El sistema debe respetar las ventanas de captura de notas configuradas para el periodo.
- **RNF05. Usabilidad:** La interfaz debe presentar claramente el periodo activo y los periodos históricos disponibles para consulta.
- **RNF06. Disponibilidad de consulta:** La información de los periodos debe poder consultarse cuando el sistema esté disponible y el usuario cuente con los permisos necesarios.

## Referencias

- Diagrama de casos de uso del Módulo Periodo proporcionado para el proyecto.
- Especificaciones y reglas de operación del Sistema de Control Escolar.



