# Proyecto Final

# Tabla de contenido

- [Introducción](#i-introducción)
- [Contexto del proyecto](#ii-contexto-del-proyecto)
- [Alcance del proyecto](#iii-alcance-del-proyecto)
- [Requerimientos](#iv-requerimientos)
- [Modelado del sistema](#v-modelado-del-sistema)
- [Índice de módulos](#índice-de-módulos)
- [Autenticación y autorización](#autenticación-y-autorización)

# I. Introducción

# II. Contexto del proyecto

El diagrama de contexto muestra el límite del sistema y sus intercambios con el alumnado, el profesorado, la coordinación académica y Control Escolar.

[Fuente PlantUML del diagrama de contexto](./docs/architecture/diagrams/nivel-0-contexto/n0-sistema-contexto.wsd)

![Diagrama de contexto del Sistema de Control Escolar](./docs/architecture/diagrams/nivel-0-contexto/n0-sistema-contexto.png)

## 2.1. Problemas que se pretenden resolver
El presente sistema de control escolar es una herramienta fundamental para la administración de las actividades académicas de una institución educativa.
En el desarrollo de este proyecto buscamos optimizar la organización de la información, la accesibilidad de sus funciones y la interacción con los usuarios, lo que puede complicar la realización de trámites y consultas académicas.

A partir del análisis de desarrollo de un sistema de control escolar, identificamos la oportunidad de desarrollar una alternativa que integre los principales procesos académicos y administrativos de la institución.

Entre los principales problemas que se pretenden atender se encuentran:

**Gestión dispersa de la información**
La administración de datos de alumnos, profesores, asignaturas y periodos académicos requiere una organización centralizada que facilite su consulta y actualización.

**Complejidad en los procesos de inscripción**
La falta de una gestión simplificada de las inscripciones puede dificultar el registro y seguimiento durante los periodo académicos.

**Dificultades en la organización académica**
La administración de calendarios, aulas y asignaturas requiere una coordinación adecuada para evitar inconsistencias y facilitar la planificación de las actividades escolares.

**Seguimiento de evaluaciones y calificaciones**
Es necesario contar con herramientas que permitan administrar los exámenes y consultar los resultados académicos de manera organizada.

**Experienncia de Usuario poco intuitiva**
Una interfaz compleja o poco organizada puede dificultar el acceso a las funciones del sistema, especialmente para usuarios que no tienen experiencia con este tipo de plataformas.

**Falta de Integración entre procesos**
La ausencia de una conexión adecuada entre los diferentes procesos escolares puede generar duplicidad de información y dificultar la administración general de la institución.

Por lo anterior, se propone desarrollar un sistema de control escolar que integre los módulo de Periodos, Alumnos, Profesores, Asignaturas, Calendario, Aulas, Calificaciones, Catálogo de Exámenes e Inscripciones. La finalidad es proporcionar una solución centralizada, organizada y fácil de utilizar, que permita optimizar las gestión académica y administrativa, así como mejorar la experiencia de los usuarios involucrados.

## 2.2. Oportunidades que buscan aprovechar
El desarrollo de este sistema representa una oportunidad para optimizar y modernizar los procesos de gestión escolar mediante la implementación de una plataforma digital centralizada. Buscamos aprovechar las posibilidades que ofrecen las tecnologías de la información para reducir las actividades manuales, evitar la duplicidad de información y facilitar el acceso a los datos académicos y administrativos.

Asimismo, pretendemos mejorar la comunicación y organización entre los distintos actores de la institución, como alumnos, profesores y personal administrativo, mediante herramientas que permitan gestionar de manera más eficiente los periodos escolares, asignaturas, inscripciones, aulas, calendarios y calificacciones.

Finalmente, buscamos establecer una solución modular, organizada y escalable que pueda adaptarse a futuras necesidades, facilitando la incorporación de nuevas funcionalidades y contribuyendo a una administración escolar más eficiente, accesible y confiable.
# III. Alcance del proyecto

## 3.1 Limites del proyecto
El proyecto contempla el análisis, diseño y desarrollo de un sistema de control escolar orientado a la administración de los principales procesos académicos y administrativos de una institución educativa. Sin embargo, su alcance se encuentra delimitado por las siguientes consideraciones:

## Dentro de los límites del proyecto:
+ Desarrollo de una plataforma para centralizar y administrar la información escolar.
+ Gestión de periodos académicos, alumnos, profesores y asignaturas.
+ Administración de aulas y calendarios escolares.
+ Registro y consulta de calificaciones.
+ Gestión del catálogo de exámenes y de los procesos de inscripción.
  
## Implementación de funcionalidades de consulta, registro, actualización y eliminación de información, de acuerdo con los permisos correspondientes.

+ Organización del sistema mediante módulos independientes que faciliten su mantenimiento y evolución.
+ Fuera de los límites del proyecto:
+ Sustituir integralmente los sistemas institucionales oficiales o las plataformas administrativas existentes.
+ Realizar trámites oficiales ante dependencias educativas externas.
+ Gestionar procesos financieros, como pagos de colegiaturas, becas, facturación o administración de recursos económicos.
+ Implementar sistemas de educación virtual, videoconferencias o impartición de clases en línea.
+ Desarrollar aplicaciones móviles nativas para los distintos sistemas operativos.
+ Garantizar la integración con plataformas externas o bases de datos institucionales que no se encuentren disponibles o cuya conexión no esté contemplada en los requerimientos.
  
El desarrollo se enfocará en las funcionalidades definidas en los requerimientos del proyecto y en los recursos técnicos disponibles durante su implementación. Cualquier funcionalidad adicional que no esté contemplada en este alcance deberá evaluarse y documentarse antes de considerarse parte del sistema.
## 3.2 Exclusiones
Con el propósito de mantener un alcance definido y enfocar los esfuerzos de desarrollo en los objetivos principales del sistema de control escolar, se establecen las siguientes exclusiones:

## - Gestión financiera:
El sistema no contemplará el procesamiento de pagos, cobro de colegiaturas, facturación, administración de becas ni movimientos contables.
Educación a distancia: no se incluirán herramientas para impartir clases virtuales, realizar videoconferencias, transmitir sesiones o administrar cursos en línea.

## - Integraciones externas: 
No se desarrollarán conexiones con plataformas gubernamentales, sistemas educativos externos o servicios institucionales de terceros.
Aplicaciones móviles nativas: no se contempla el desarrollo de aplicaciones independientes para Android o iOS.

## - Infraestructura institucional: 
El equipo no será responsable de la adquisición, instalación ni mantenimiento de servidores físicos, equipos de red u otros recursos tecnológicos de la institución.

## - Migración de sistemas existentes: 
No se contempla la transferencia automatizada de información desde plataformas escolares anteriores ni la recuperación de bases de datos externas.

## - Automatización de procesos oficiales: 
El sistema no realizará trámites administrativos ante organismos educativos ni emitirá documentos con validez oficial por cuenta propia.
Soporte y mantenimiento posterior: no se incluye un servicio permanente de soporte técnico, operación institucional o mantenimiento evolutivo una vez concluida la etapa de desarrollo académico del proyecto.

Estas exclusiones permiten establecer expectativas claras sobre los resultados del proyecto y evitar la incorporación de funcionalidades que excedan los recursos, el tiempo y los objetivos establecidos para su desarrollo.
# IV. Requerimientos

## 4.1 Requerimientos funcionales (RF)

## 4.2 Requerimientos No Funcionales (RNF)

# V. Modelado del sistema

## 5.1 Diagramas UML (casos de uso, clases, secuencia, etc.)

### Actores del sistema

El modelo de actores presenta los roles generales y su especialización dentro del sistema.

[Fuente PlantUML del diagrama de actores](./docs/architecture/diagrams/nivel-0-contexto/n0-sistema-actores.wsd)

![Diagrama general de actores del Sistema de Control Escolar](./docs/architecture/diagrams/nivel-0-contexto/n0-sistema-actores.png)

### Clases del sistema

El diagrama de dominio reúne las clases y relaciones que conectan los módulos del sistema de control escolar.

[Fuente PlantUML del diagrama de clases](./docs/architecture/diagrams/nivel-0-contexto/n0-sistema-dcl.wsd)

![Diagrama general de clases del Sistema de Control Escolar](./docs/architecture/diagrams/nivel-0-contexto/n0-sistema-dcl.png)

### Casos de uso del sistema

El diagrama agrupa los objetivos principales de los módulos y los actores que los usan. Las responsabilidades con asignación de rol pendiente se muestran como funciones autorizadas. Las diferencias entre módulos se detallan en [Autenticación y autorización](#autenticación-y-autorización).

[Fuente PlantUML del diagrama de casos de uso](./docs/architecture/diagrams/nivel-0-contexto/n0-sistema-dcu.wsd)

![Diagrama general de casos de uso del Sistema de Control Escolar](./docs/architecture/diagrams/nivel-0-contexto/n0-sistema-dcu.png)

### Componentes del sistema

El modelo identifica los componentes lógicos y las principales dependencias entre módulos. La flecha apunta al módulo del que se consulta información o una regla.

[Fuente PlantUML del diagrama de componentes](./docs/architecture/diagrams/nivel-0-contexto/n0-sistema-dco.wsd)

![Diagrama general de componentes del Sistema de Control Escolar](./docs/architecture/diagrams/nivel-0-contexto/n0-sistema-dco.png)

## 5.2 Interfaz de usuario (mockups, wireframes)

# Índice de módulos

- [Alumnos](./docs/modulos/m1_alumnos.md)
- [Inicio de sesión](./docs/modulos/m1_inicioseci%C3%B3n.md)
- [Inscripciones](./modulos/modulo-inscripciones.md)
- [Periodos escolares](./modulos/m10_periodo.md)
- [Profesores](./docs/modulos/m3_profesores.md)
- [Asignaturas y materias](./modulos/m4_asignaturas.md)
- [Calendario de exámenes](./modulos/m5_calendarioExs.md)
- [Aulas y grupos](./modulos/m8_Aulas.md)
- [Registro de calificaciones](./modulos/m8_calificaciones.md)
- [Catálogo de exámenes](./modulos/m9_catalogo_examenes.md)

## Autenticación y autorización

Inicio de sesión identifica al usuario y gestiona su sesión. Los permisos de operación se determinan por el rol y por las condiciones de cada módulo, como el grupo asignado, el registro propio o una ventana vigente.

| Módulo | Rol documentado | Operaciones y alcance |
|---|---|---|
| [Inicio de sesión](./docs/modulos/m1_inicioseci%C3%B3n.md) | Usuario con cuenta | Iniciar y cerrar sesión, cambiar o recuperar su contraseña. |
| [Alumnos](./docs/modulos/m1_alumnos.md) | Control Escolar / Administrador, Alumno | Control Escolar administra expedientes y bajas. El alumno consulta su propio expediente, su historial y constancias, y edita sus datos de contacto y domicilio. |
| [Inscripciones](./modulos/modulo-inscripciones.md) | Alumno, Administrador / Coordinador | El alumno consulta la oferta, selecciona materias y confirma la inscripción. El responsable administra ventanas, cupos y ajustes. |
| [Periodos escolares](./modulos/m10_periodo.md) | Control Escolar, Profesor, Alumno | Control Escolar administra periodos y ventanas. El profesor consulta fechas de captura. El alumno consulta plazos de inscripción. |
| [Profesores](./docs/modulos/m3_profesores.md) | Administrador escolar, Profesor | El administrador gestiona el padrón docente. Cada profesor consulta su perfil y solo puede actualizar los campos autorizados del perfil asociado a su sesión. |
| [Asignaturas y materias](./modulos/m4_asignaturas.md) | Alumno, Profesor, Coordinación académica | El alumno consulta el plan y su avance. El profesor consulta información y temarios. Coordinación gestiona asignaturas, seriación y planes de estudio. |
| [Calendario de exámenes](./modulos/m5_calendarioExs.md) | Administrador / Coordinador, Alumno, Profesor aplicador | El responsable programa y publica. El alumno consulta su calendario. El profesor aplicador consulta su calendario de aplicación y la lista de asistencia. |
| [Aulas y grupos](./modulos/m8_Aulas.md) | Alumno, Profesor, Administrador / Coordinador | Alumno y profesor consultan disponibilidad y horarios. El profesor solicita espacio. El responsable administra y asigna los espacios. |
| [Registro de calificaciones](./modulos/m8_calificaciones.md) | Profesor, Personal de Control Escolar, Alumno | El profesor captura calificaciones y asistencia y cierra actas de sus grupos. Control Escolar oficializa. El alumno consulta sus resultados y solicita revisión. |
| [Catálogo de exámenes](./modulos/m9_catalogo_examenes.md) | Personal de Control Escolar, Profesor, Alumno | Profesor y alumno consultan los tipos activos y requisitos. El módulo asigna el alta y los cambios a Control Escolar. La responsabilidad debe conciliarse con Coordinación académica. |

**Acuerdos pendientes**

- Precisar con Inicio de sesión cómo se vincula la cuenta al perfil de Profesor y qué campos admite la autoedición.
- Conciliar los permisos administrativos de Inscripciones, Calendario y Aulas. Sus modelos usan la denominación «Administrador / Coordinador».
- Conciliar la administración de tipos y requisitos de examen. El diagrama general de actores la atribuye a Coordinación académica, mientras que el módulo de Catálogo la asigna a Control Escolar.

# Abreviaturas

| Sigla | Significado en el proyecto |
| --- | --- |
| UML | Lenguaje Unificado de Modelado (*Unified Modeling Language*). |
| RF | Requerimiento funcional. Identifica una función o comportamiento del sistema. |
| RNF | Requerimiento no funcional. Identifica una condición o restricción, por ejemplo, de seguridad. |
| CU / UC | Caso de uso (*use case*). Identifica una interacción que permite a un actor alcanzar un objetivo. |
| DCU | Diagrama de casos de uso. Muestra los actores y los casos en los que participan. |
| DCL | Diagrama de clases. Muestra las clases del modelo y sus relaciones. |
| DCO | Diagrama de componentes. Muestra componentes y sus dependencias. |
| DAC | Diagrama de actividades. Muestra el flujo de acciones y decisiones. |
| DSE | Diagrama de secuencia. Muestra el orden de los mensajes entre participantes de un escenario. |
| DES | Diagrama de estados. Muestra los estados de un objeto y las transiciones entre ellos. |

# Nomenclaturas

| Convención | Uso |
| --- | --- |
| `n0`, `n1`, `n2` | Nivel del modelo. `n0` corresponde al sistema completo, `n1` a un módulo y `n2` a modelos de detalle, que también pueden abarcar varios módulos. |
| `m<N>` | Identificador de módulo en los nombres de diagramas. Por ejemplo, `m3` identifica Profesores. Usa el identificador del módulo que documentas. |
| `RF-01`, `RNF-01` | Identificadores de requerimientos. En las referencias entre módulos, indica también el módulo al que pertenecen. |
| `UC1`, `UC01`, `CU01`, `cu01` | Variantes de identificación de casos de uso. Cita el identificador tal como aparece en la ficha del módulo. En los nombres de los diagramas por caso se usa el sufijo `cu` seguido de dos dígitos. |
| `.md`, `.wsd`, `.png` | Markdown para documentación, PlantUML para la fuente del diagrama e imagen PNG para su consulta. La fuente y la imagen de un diagrama comparten el nombre base. |

En los nombres de diagramas se usan minúsculas y guiones para separar nivel, ámbito y tipo de diagrama. Si el diagrama corresponde a un caso de uso o describe los estados de un objeto, agrega el identificador del caso o el nombre del objeto al final.

| Archivo | Cómo se lee |
| --- | --- |
| [`n0-sistema-dcu.wsd`](./docs/architecture/diagrams/nivel-0-contexto/n0-sistema-dcu.wsd) | Casos de uso del sistema completo. |
| [`n1-m3-profesores-dse-cu03.wsd`](./docs/architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dse-cu03.wsd) | Secuencia del caso `UC3` en Profesores. |
| [`n1-m3-profesores-des-alta.wsd`](./docs/architecture/diagrams/nivel-1-modulos/n1-m3-profesores-des-alta.wsd) | Estados del proceso de alta en Profesores. |
| [`n2-m6-m9-datos.wsd`](./docs/architecture/diagrams/nivel-2-especiales/n2-m6-m9-datos.wsd) | Modelo de datos compartido entre Calificaciones y Catálogo de exámenes. |

Usa los nombres del [modelo general de actores](#actores-del-sistema) para los roles compartidos. Por ejemplo, escribe **Profesor** de forma consistente en fichas y diagramas. Conserva las especializaciones documentadas, como **Profesor aplicador**, cuando el modelo distinga el rol. Nombra los casos de uso con un verbo en infinitivo y su objeto, como **Registrar profesor**. Usa un mismo término para cada concepto compartido en casos de uso, diagramas y diccionario de datos.

# Referencias bibliográficas
