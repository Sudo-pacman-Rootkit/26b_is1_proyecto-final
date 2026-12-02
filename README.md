# Proyecto Final

# Tabla de contenido

# I. Introducción

# II. Contexto del proyecto

{TODO diagrama de contexto del proyecto png}

{TODO diagrama de contexto codigo fuente uml - una referencia}

## 2.1. Problemas que se pretenden resolver

El presente sistema de control escolar es una herramienta fundamental para la administración de las actividades académicas de una institución educativa.
En el desarrollo de este proyecto buscamos optimizar la organización de la información, la accesibilidad de sus funciones y la interacción con los usuarios, evitando complicaciones en la realización de trámites y consultas académicas.

A partir del análisis de un sistema de control escolar, identificamos la oportunidad de desarrollar una alternativa que integre los principales procesos académicos y administrativos de la institución.

Entre los principales problemas que se pretenden atender se encuentran:

**Gestión dispersa de la información**

La administración de datos de alumnos, profesores, asignaturas y periodos académicos requiere una organización centralizada que facilite su consulta y actualización.

**Complejidad en los procesos de inscripción**

La falta de una gestión simplificada de las inscripciones puede dificultar el registro y seguimiento durante los periodos académicos.

**Dificultades en la organización académica**

La administración de calendarios, aulas y asignaturas requiere una coordinación adecuada para evitar inconsistencias y facilitar la planificación de las actividades escolares.

**Seguimiento de evaluaciones y calificaciones**

Es necesario contar con herramientas que permitan administrar los exámenes y consultar los resultados académicos de manera organizada.

**Experiencia de usuario poco intuitiva**

Una interfaz compleja o poco organizada puede dificultar el acceso a las funciones del sistema, especialmente para usuarios que no tienen experiencia con este tipo de plataformas.

**Falta de integración entre procesos**

La ausencia de una conexión adecuada entre los diferentes procesos escolares puede generar duplicidad de información y dificultar la administración general de la institución.

Por lo anterior, se propone desarrollar un sistema de control escolar que integre los módulos de Periodos, Alumnos, Profesores, Asignaturas, Calendario, Aulas, Calificaciones, Catálogo de Exámenes e Inscripciones. La finalidad es proporcionar una solución centralizada, organizada y fácil de utilizar, que permita optimizar la gestión académica y administrativa, así como mejorar la experiencia de los usuarios involucrados.

## 2.2. Oportunidades que buscan aprovechar
El desarrollo de este sistema representa una oportunidad para optimizar y modernizar los procesos de gestión escolar mediante la implementación de una plataforma digital centralizada. Buscamos aprovechar las posibilidades que ofrecen las tecnologías de la información para reducir las actividades manuales, evitar la duplicidad de información y facilitar el acceso a los datos académicos y administrativos.

El desarrollo del Sistema de Control Escolar representa una oportunidad para mejorar la organización y administración de los procesos académicos mediante una solución modular e integrada.

Entre las principales oportunidades que se buscan aprovechar se encuentran:

- **Centralización de la información:** Integrar los registros de alumnos, profesores, asignaturas, periodos y evaluaciones para facilitar su consulta y actualización.
- **Automatización de validaciones:** Incorporar mecanismos que permitan verificar requisitos de inscripción, disponibilidad de cupos, periodos de captura y condiciones para presentar exámenes.
- **Mejor coordinación académica:** Facilitar la relación entre los módulos de inscripciones, asignaturas, calendario de exámenes, aulas y registro de calificaciones.
- **Mayor integridad y trazabilidad:** Establecer controles para identificar modificaciones, conservar historiales y mantener registros consistentes.
- **Acceso organizado a la información:** Permitir que cada usuario consulte y realice las operaciones correspondientes de acuerdo con sus responsabilidades.
- **Generación de información académica:** Facilitar la consulta de resultados, historiales, reportes de aprovechamiento y datos relacionados con la actividad escolar.
- **Facilidad de mantenimiento y crecimiento:** Utilizar una estructura modular que permita actualizar o ampliar funcionalidades sin modificar innecesariamente el resto del sistema.

Estas oportunidades buscan establecer una base para mejorar la administración escolar y facilitar la integración de los diferentes procesos institucionales.

Asimismo, pretendemos mejorar la comunicación y organización entre los distintos actores de la institución, como alumnos, profesores y personal administrativo, mediante herramientas que permitan gestionar de manera más eficiente los periodos escolares, asignaturas, inscripciones, aulas, calendarios y calificaciones.

Finalmente, buscamos establecer una solución modular, organizada y escalable que pueda adaptarse a futuras necesidades, facilitando la incorporación de nuevas funcionalidades y contribuyendo a una administración escolar más eficiente, accesible y confiable.

# III. Alcance del proyecto

El proyecto contempla el análisis y diseño de un Sistema de Control Escolar integrado por módulos que permiten gestionar diferentes actividades académicas y administrativas. Cada módulo cuenta con responsabilidades específicas y establece relaciones con otros componentes para compartir la información necesaria.

El alcance general comprende los siguientes procesos:

- Administración de información de alumnos y profesores.
- Gestión de periodos escolares y procesos de inscripción.
- Consulta y administración de asignaturas, materias y planes de estudio.
- Organización de grupos y asignación de aulas.
- Programación y consulta de calendarios de exámenes.
- Administración del catálogo de tipos de examen y sus requisitos.
- Captura, consulta, revisión y oficialización de calificaciones.
- Administración de información académica y generación de reportes relacionados con los procesos escolares.

La propuesta también contempla la definición de actores, permisos, requerimientos funcionales y no funcionales, así como modelos UML y diagramas de arquitectura que permitan describir la estructura y las interacciones del sistema.

## 3.1 Límites del proyecto
El sistema se enfoca en los procesos académicos y administrativos relacionados directamente con el control escolar. Su funcionamiento se delimita a las responsabilidades establecidas para cada módulo y a la información necesaria para mantener la comunicación entre ellos.

Los principales límites son:

- Cada módulo administra únicamente las funciones que le corresponden.
- La programación de exámenes se gestiona desde el módulo Calendario de Exámenes, mientras que el registro de resultados corresponde al módulo Registro de Calificaciones.
- El Catálogo de Exámenes administra los tipos de evaluación y sus requisitos, pero no programa fechas, horarios ni aulas.
- El módulo de Profesores administra la información docente, pero no contempla la gestión de nómina ni contratación.
- Los procesos de inscripción dependen de la información académica, los periodos vigentes y la disponibilidad de grupos y asignaturas.
- Las operaciones administrativas deben realizarse conforme a los permisos definidos para cada tipo de usuario.

## 3.2 Exclusiones
Quedan fuera del alcance principal del proyecto las siguientes funcionalidades:

- Administración de nómina, pagos salariales y procesos de contratación de profesores.
- Gestión financiera y contable general de la institución.
- Implementación de servicios externos de correo y notificaciones como componentes obligatorios.
- Desarrollo de un repositorio institucional independiente para almacenar temarios.
- Gestión de procesos ajenos a las actividades académicas y administrativas documentadas en los módulos.

Las posibles integraciones con servicios externos, como autenticación institucional, correo electrónico y repositorios de documentos, se consideran propuestas que requieren validación antes de formar parte de una implementación definitiva.

# IV. Requerimientos
Los requerimientos del Sistema de Control Escolar establecen las funcionalidades y condiciones que debe cumplir cada módulo para satisfacer las necesidades de los usuarios. Se dividen en requerimientos funcionales, que describen las operaciones que debe realizar el sistema, y requerimientos no funcionales, que establecen las características de calidad, seguridad y desempeño esperadas.

## 4.1 Requerimientos funcionales (RF)
Los requerimientos funcionales describen las operaciones que permiten administrar y consultar la información académica y escolar. De acuerdo con la organización modular del proyecto, se identifican las siguientes funcionalidades generales:

- **Gestión de alumnos:** Registrar, consultar y actualizar la información personal y académica de los estudiantes.
- **Gestión de profesores:** Administrar los registros docentes y permitir la consulta y actualización del perfil propio.
- **Gestión de periodos escolares:** Registrar, activar y finalizar periodos, así como configurar las ventanas de captura de calificaciones.
- **Gestión de inscripciones:** Consultar la oferta académica, seleccionar asignaturas, validar horarios y cupos, y confirmar inscripciones.
- **Gestión de asignaturas:** Consultar y administrar materias, planes de estudio, seriación y avance curricular.
- **Gestión de aulas y grupos:** Administrar espacios, capacidades y recursos, así como validar su disponibilidad y asignación.
- **Calendario de exámenes:** Programar evaluaciones, asignar horarios y espacios, detectar conflictos y permitir consultas personalizadas.
- **Catálogo de exámenes:** Registrar tipos de examen, configurar requisitos y establecer esquemas de evaluación.
- **Registro de calificaciones:** Capturar resultados, generar y oficializar actas, gestionar revisiones y rectificaciones, y consultar reportes académicos.

Cada módulo contiene sus propios requerimientos funcionales detallados, actores y diagramas de casos de uso, los cuales se encuentran documentados en la carpeta `modulos` del repositorio.

## 4.2 Requerimientos No Funcionales (RNF) 

# V. Modelado del sistema

## 5.1 Diagramas UML (casos de uso, clases, secuencia, etc.)

{TODO - vista general de los modulos - diagrama de herencia de usuarios/roles/actores}

{TODO - vista general de los modulos - diagrama de casos de uso}

{TODO - vista general de los modulos - diagrama de componentes}

### Diagrama de clases — Equipo 6 (Registro de Calificaciones y Catálogo de Exámenes)

El proyecto lleva un solo diagrama de clases. Esta es la parte del Equipo 6: muestra las clases de Registro de
Calificaciones (Acta, Calificacion, Asistencia y SolicitudRevision) y de Catálogo de Exámenes (TipoExamen), con sus
atributos (`-`, privados) y operaciones (`+`, públicas). El rombo negro (composición) indica que las calificaciones no
existen sin su acta. En gris aparecen las clases de otros módulos con las que se conectan (Alumno, Grupo y
ExamenProgramado), para unirlo al diagrama general.

Código fuente: [e6_clases_calificaciones_catalogo.uml](./docs/architecture/diagrams/e6_clases_calificaciones_catalogo.uml)

![Diagrama de clases del Equipo 6](./docs/architecture/diagrams/e6_clases_calificaciones_catalogo.png)

### Modelo entidad-relación — Equipo 6

Muestra las tablas que guardan los datos de Registro de Calificaciones y Catálogo de Exámenes y cómo se relacionan.
Las tablas en gris (alumno y grupo) pertenecen a otros módulos.

Código fuente: [e6_er_calificaciones_catalogo.uml](./docs/architecture/diagrams/e6_er_calificaciones_catalogo.uml)

![Modelo entidad-relación del Equipo 6](./docs/architecture/diagrams/e6_er_calificaciones_catalogo.png)

## 5.2 Interfaz de usuario (mockups, wireframes)

# Índice de Módulos
- [Módulo 1: Alumnos](./modulos/m1_alumnos.md)
- [Módulo 2: Inscripciones](./modulos/modulo-inscripciones.md)
- [Módulo 4: Asignaturas/Materias](./modulos/m4_asignaturas.md)
- [Módulo 5: Calendario de Exámenes](./modulos/m5_calendarioExs.md)
- [Módulo 8: Aulas](./modulos/m8_Aulas.md)
- [Módulo Registro de calificaciones (Equipo 6)](./modulos/m8_calificaciones.md)
- [Módulo Catálogo de exámenes (Equipo 6)](./modulos/m9_catalogo_examenes.md)

## Autenticación y autorización

{TODO - tabla de asignación de permisos roles versus módulos}

# Abreviaturas
- **RF:** Requerimiento funcional.
- **RNF:** Requerimiento no funcional.
- **UC:** Caso de uso (*use case*).
- **UML:** Lenguaje Unificado de Modelado.
- **ER:** Modelo entidad-relación.
- **NP:** No presentó (calificación de un alumno que no se presentó al examen).

# Nomenclaturas
Nombres de archivo que usa el Equipo 6:

| Archivo | Qué es | Ejemplo |
|---|---|---|
| `mN_nombre.md` | Documento del módulo N | `m8_calificaciones.md` |
| `ucNN_accion_tipo.puml` | Diagrama de un caso de uso; `tipo` es componentes, secuencia o actividades | `uc01_capturar_calificaciones_secuencia.puml` |
| `estados_objeto.puml` | Diagrama de estados de un objeto | `estados_acta.puml` |
| `eN_nombre.uml` (en `docs/architecture/diagrams`) | Diagrama de arquitectura del equipo N | `e6_clases_calificaciones_catalogo.uml` |
| `.puml` / `.uml` y `.png` | Código fuente PlantUML y su imagen; llevan el mismo nombre | `estados_acta.puml` y `estados_acta.png` |

# Referencias bibliográficas