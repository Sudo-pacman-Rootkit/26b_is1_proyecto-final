# Sistema de Control Escolar

## Tabla de contenido

[Introducción](#introducción) · [Contexto](#contexto) · [Alcance](#alcance) · [Requerimientos](#requerimientos) · [Modelo del sistema](#modelo-del-sistema) · [Índice de módulos](#índice-de-módulos) · [Roles](#roles-y-permisos) · [Glosario](#glosario-y-nomenclatura)

## Introducción

El presente proyecto tiene como finalidad realizar el análisis, especificación y modelado de un sistema de control escolar, como parte de la materia de Ingeniería de Software I.

La propuesta surge de la necesidad de mejorar la organización y administración de los procesos académicos y administrativos de la UAEMéx, considerando las problemáticas que pueden presentarse en la gestión de alumnos, asignaturas, profesores, inscripciones, periodos escolares, grupos, aulas, horarios y registro de calificaciones.

El sistema de control escolar propuesto busca centralizar la información y establecer una organización adecuada de los diferentes procesos que intervienen en la administración académica, mediante la división de sus funcionalidades en módulos relacionados entre sí.

Asimismo, se contempla la participación de distintos usuarios, como alumnos, profesores, coordinadores, personal administrativo, directivos y administradores del sistema, quienes tendrán diferentes responsabilidades y niveles de acceso de acuerdo con las funciones que desempeñan dentro de la institución.

El desarrollo del proyecto comprende la identificación de necesidades, definición de requerimientos funcionales y no funcionales, delimitación del alcance y elaboración de modelos UML que permitan representar el comportamiento, estructura y organización del sistema propuesto.

Es importante mencionar que este proyecto se enfoca exclusivamente en la documentación y especificación del sistema, por lo que no contempla su programación, construcción o implementación.

El sistema conecta la organización del Periodo escolar con las inscripciones, la programación de exámenes y el registro de resultados. Un Alumno puede seguir su trayectoria desde la selección de un grupo hasta la consulta de una calificación oficial.
# II. Contexto del proyecto

El sistema conecta la organización del Periodo escolar con las inscripciones, la programación de exámenes y el registro de resultados. Un Alumno puede seguir su trayectoria desde la selección de un grupo hasta la consulta de una calificación oficial.

## Contexto

### Problemas que se pretenden resolver

El presente sistema de control escolar es una herramienta fundamental para la administración de las actividades académicas de una institución educativa.
En el desarrollo de este proyecto buscamos optimizar la organización de la información, la accesibilidad de sus funciones y la interacción con los usuarios para facilitar los trámites y las consultas académicas.

A partir del análisis de desarrollo de un sistema de control escolar, identificamos la oportunidad de desarrollar una alternativa que integre los principales procesos académicos y administrativos de la institución.

Entre los principales problemas que se pretenden atender se encuentran:

**Gestión dispersa de la información**
La administración de datos de alumnos, profesores, materias y periodos académicos requiere una organización centralizada que facilite su consulta y actualización.

**Complejidad en los procesos de inscripción**
La falta de una gestión simplificada de las inscripciones puede dificultar el registro y seguimiento durante los periodos académicos.

**Dificultades en la organización académica**
La administración de calendarios, aulas y materias requiere una coordinación adecuada para evitar inconsistencias y facilitar la planificación de las actividades escolares.

**Seguimiento de evaluaciones y calificaciones**
Es necesario contar con herramientas que permitan administrar los exámenes y consultar los resultados académicos de manera organizada.

**Experiencia de usuario poco intuitiva**
Una interfaz compleja o poco organizada puede dificultar el acceso a las funciones del sistema, especialmente para usuarios que no tienen experiencia con este tipo de plataformas.

**Falta de Integración entre procesos**
La ausencia de una conexión adecuada entre los diferentes procesos escolares puede generar duplicidad de información y dificultar la administración general de la institución.

Por lo anterior, se propone desarrollar un sistema de control escolar que integre los módulos de Periodo escolar, Alumnos, Profesores, Materias, Calendario de exámenes, Aulas, Registro de calificaciones, Catálogo de exámenes e Inscripciones. La finalidad es proporcionar una solución centralizada, organizada y fácil de utilizar, que permita optimizar la gestión académica y administrativa, así como mejorar la experiencia de los usuarios involucrados.

![Contexto general](docs/architecture/diagrams/nivel-0-contexto/n0-sistema-contexto.png)

[Fuente editable · Contexto general](docs/architecture/diagrams/nivel-0-contexto/n0-sistema-contexto.wsd)

**Oportunidades.** Una sola lista de inscritos permite contrastar actas y asistencia. Un catálogo compartido permite aplicar el mismo tipo de examen en la programación y en el registro de calificaciones.

## Alcance

El sistema abarca usuarios y acceso, alumnos, profesores, materias, grupos, inscripciones, periodos escolares, aulas, calendario, catálogo y calificaciones. La institución define sus políticas académicas. El proyecto documenta su aplicación en el sistema. La adquisición de infraestructura física y la prestación de cursos virtuales quedan fuera del alcance descrito.

## Requerimientos

| Tipo | Requerimiento general | Evidencia esperada |
|---|---|---|
| RF | Organizar materias, profesores, periodos y grupos. | La oferta identifica materia, grupo y periodo. |
| RF | Gestionar inscripciones y consultar la trayectoria del Alumno. | El grupo proporciona la lista de inscritos. |
| RF | Programar exámenes con tipo, fecha y espacio o Modalidad virtual. | El Calendario consulta tipo y disponibilidad. |
| RF | Registrar asistencia y resultados, oficializar actas y atender solicitudes. | El Alumno consulta su resultado vigente y el historial permite explicar una rectificación. |
| RNF | Restringir cada operación según el rol y los registros a cargo del usuario. | Un Alumno solo consulta sus resultados. |
| RNF | Conservar integridad y trazabilidad al modificar datos oficiales. | El historial identifica responsable, motivo, valores y resolución. |
| RNF | Presentar resultados comprensibles y consistentes entre módulos. | La misma evaluación se identifica por grupo, periodo y tipo en calendario y acta. |

## Modelo del sistema

La herencia distingue los roles institucionales y la función de aplicación que puede desempeñar un Profesor.

![Modelo general · herencia de actores](docs/architecture/diagrams/nivel-0-contexto/n0-sistema-actores.png)

[Fuente editable · Modelo general · herencia de actores](docs/architecture/diagrams/nivel-0-contexto/n0-sistema-actores.wsd)

Los casos generales muestran qué resultado obtiene cada actor al usar el sistema.

![Modelo general · casos de uso](docs/architecture/diagrams/nivel-0-contexto/n0-sistema-dcu.png)

[Fuente editable · Modelo general · casos de uso](docs/architecture/diagrams/nivel-0-contexto/n0-sistema-dcu.wsd)

Las flechas indican qué componente consulta o comunica información a otro.

![Modelo general · componentes](docs/architecture/diagrams/nivel-0-contexto/n0-sistema-dco.png)

[Fuente editable · Modelo general · componentes](docs/architecture/diagrams/nivel-0-contexto/n0-sistema-dco.wsd)

El modelo de clases reúne las entidades que conectan los módulos. Un tipo tiene versiones de requisitos. El acta conserva la versión aplicable y agrupa los resultados de los inscritos.

![Modelo general · clases](docs/architecture/diagrams/nivel-0-contexto/n0-sistema-dcl.png)

[Fuente editable · Modelo general · clases](docs/architecture/diagrams/nivel-0-contexto/n0-sistema-dcl.wsd)

### Interfaz de usuario

El acceso inicia con la cuenta institucional. La navegación se organiza por rol. El Alumno pasa de su carga académica al calendario y sus resultados. El Profesor selecciona un grupo para consultar inscritos, registrar asistencia o capturar resultados. El área de control escolar consulta actas y solicitudes pendientes.

## Índice de módulos

| Documento | Responsabilidad |
|---|---|
| [Alumnos](modulos/m1_alumnos.md) | Trayectoria y consultas personales |
| [Inscripciones](modulos/modulo-inscripciones.md) | Selección e inscripción en grupos |
| [Periodo escolar](modulos/m02_periodo.md) | Vigencia y Ventana de captura |
| [Profesores](modulos/m3_profesores.md) | Plantilla y perfiles |
| [Materias](modulos/m4_asignaturas.md) | Información académica y plan de estudios |
| [M5 · Calendario de exámenes](modulos/m5_calendarioExs.md) | Programación de evaluaciones |
| [M6 · Registro de calificaciones](docs/modulos/m6_calificaciones.md) | Asistencia, actas, revisión y rectificación |
| [M8 · Aulas](modulos/m8_Aulas.md) | Asignación y disponibilidad de espacios |
| [M9 · Catálogo de exámenes](docs/modulos/m9_catalogo_examenes.md) | Tipos y requisitos de evaluación |

## Roles y permisos

| Rol | Operaciones representativas |
|---|---|
| Alumno | Consultar horarios, resultados y tipos de examen. Presentar Solicitud de revisión. |
| Profesor | Capturar resultados del grupo, cerrar actas, responder revisiones y presentar Solicitud de rectificación. |
| Profesor con función de aplicador | Consultar las evaluaciones que le corresponde aplicar. |
| Coordinador académico | Organizar la actividad académica y administrar el Catálogo de exámenes. |
| Personal de control escolar | Oficializar actas, autorizar o rechazar rectificaciones y registrar la resolución. |
| Administrador escolar | Administrar cuentas, profesores y permisos del sistema. |

## Glosario y nomenclatura

| Término | Uso en el proyecto |
|---|---|
| Materia | Unidad académica del plan de estudios. Un grupo corresponde a una oferta concreta. |
| Periodo escolar | Ciclo académico al que pertenecen grupos y evaluaciones. |
| Ventana de captura | Intervalo autorizado para registrar calificaciones. |
| Periodo de exámenes | Intervalo en que el Calendario de exámenes programa evaluaciones. |
| Catálogo de exámenes | Tipos y requisitos para evaluar. |
| Calendario de exámenes | Evaluaciones concretas con fecha, grupo y modalidad. |
| Solicitud de revisión | Petición del Alumno para que el Profesor revise un resultado oficial. |
| Solicitud de rectificación | Petición del Profesor para corregir un resultado con autorización y registro del Personal de control escolar. |
| Aula / Auditorio | Espacios físicos con disponibilidad y aforo. |
| Modalidad virtual | Forma de aplicación en línea que puede prescindir de espacio físico. |

**Abreviaturas.** RF significa requerimiento funcional, RNF requerimiento no funcional, UC caso de uso, UML lenguaje unificado de modelado, ER entidad-relación y NP «No presentó».

Los documentos de M6 y M9 usan la forma `mN_nombre.md`. Los diagramas se identifican por nivel, módulo y tipo. Por ejemplo, `n1-m6-calificaciones-dse-cu01.wsd` es la secuencia de UC01 y su imagen lleva el mismo nombre con extensión PNG. DCU identifica casos de uso, DSE secuencias, DAC actividades, DCO componentes, DES estados y DCL clases.

## Referencias

[Asignación de equipos](teams-info.md) · [Modelos de arquitectura](docs/architecture/diagrams/README.md) · [Criterios de documentación](https://github.com/wichis/26b_is1_proyecto-final/issues/81) · [Estructura](https://github.com/wichis/26b_is1_proyecto-final/issues/82) · [Entrega](https://github.com/wichis/26b_is1_proyecto-final/issues/83) · [Formato](https://github.com/wichis/26b_is1_proyecto-final/issues/84)
