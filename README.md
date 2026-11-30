# Proyecto Final

# Tabla de contenido

# I. Introducción

# II. Contexto del proyecto

{TODO diagrama de contexto del proyecto png}

{TODO diagrama de contexto codigo fuente uml - una referencia}

## 2.1. Problemas que se pretenden resolver

La gestión de los procesos escolares implica el manejo constante de información relacionada con alumnos, profesores, asignaturas, periodos académicos, inscripciones y evaluaciones. Cuando estos procesos se administran mediante procedimientos separados o registros no centralizados, pueden presentarse dificultades para consultar, actualizar y mantener la consistencia de la información.

Entre los principales problemas que se buscan atender se encuentran:

- **Dispersión de la información académica:** La información de alumnos, profesores, materias y evaluaciones puede encontrarse distribuida en diferentes registros, dificultando su consulta y actualización.
- **Inconsistencias en los procesos de inscripción:** La selección de asignaturas puede generar conflictos cuando no se validan adecuadamente los horarios, requisitos académicos y cupos disponibles.
- **Dificultades en la administración de periodos escolares:** La falta de control centralizado sobre las fechas de inicio, finalización y ventanas de captura puede ocasionar confusiones en los procesos académicos.
- **Conflictos en la programación de espacios y evaluaciones:** La asignación de aulas y horarios requiere verificar la disponibilidad de los espacios y evitar empalmes entre actividades, alumnos y profesores.
- **Errores en el registro de calificaciones:** La captura, modificación y oficialización de resultados requiere controles que garanticen la integridad de la información y permitan identificar a los responsables de cada operación.
- **Falta de seguimiento académico:** La consulta del avance curricular, historial de calificaciones y situación escolar requiere información relacionada entre diferentes áreas del sistema.

Ante estas necesidades, se propone un Sistema de Control Escolar modular que permita organizar los procesos, establecer validaciones y facilitar el intercambio de información entre las diferentes áreas académicas y administrativas.

## 2.2. Oportunidades que buscan aprovechar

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

## 5.2 Interfaz de usuario (mockups, wireframes)

# Índice de Módulos
- [Módulo 2: Inscripciones](./modulos/modulo-inscripciones.md)
- [Módulo 4: Asignaturas/Materias](./modulos/m4_asignaturas.md)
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
