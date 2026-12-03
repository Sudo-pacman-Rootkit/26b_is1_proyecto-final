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

Los identificadores de esta sección corresponden al sistema completo. La [documentación de cada módulo](#índice-de-módulos) detalla sus casos de uso, datos y reglas. Los roles administrativos pendientes de conciliación se describen en [Autenticación y autorización](#autenticación-y-autorización).

## 4.1 Requerimientos funcionales (RF)

El sistema debe ofrecer las siguientes funciones dentro del alcance definido. El [diagrama general de casos de uso](#casos-de-uso-del-sistema) muestra los actores que intervienen.

| ID | El sistema debe permitir | Referencia |
| --- | --- | --- |
| RF-01 | Iniciar y cerrar sesión con una cuenta institucional, cambiar la contraseña y solicitar su recuperación desde el correo registrado. | [Inicio de sesión](docs/modulos/m1-inicio-sesion.md) |
| RF-02 | Al personal autorizado, registrar alumnos con matrícula única, consultar y actualizar expedientes y gestionar cambios de estatus. Al alumno, consultar su expediente e historial académico y actualizar los datos de contacto y domicilio permitidos. | [Alumnos](docs/modulos/m1-alumnos.md) |
| RF-03 | Al administrador escolar, registrar, consultar, actualizar y dar de baja profesores. Al profesor, consultar su perfil y actualizar los campos autorizados. | [Profesores](docs/modulos/m3-profesores.md) |
| RF-04 | A Control Escolar, configurar los periodos escolares y sus ventanas operativas. Al alumno y al profesor, consultar las fechas de inscripción y captura que les correspondan. | [Periodos escolares](docs/modulos/m10-periodos-escolares.md) |
| RF-05 | A Coordinación académica, administrar asignaturas, seriaciones y planes de estudio. Al alumno y al profesor, consultar la información curricular que les corresponda. | [Asignaturas y materias](docs/modulos/m4-asignaturas.md) |
| RF-06 | Al alumno, consultar la oferta, seleccionar materias, confirmar su inscripción y consultar el horario resultante. La confirmación debe comprobar la ventana vigente y el cupo disponible. | [Inscripciones](docs/modulos/m2-inscripciones.md) |
| RF-07 | Al responsable autorizado, gestionar los cupos y los ajustes de inscripción. | [Inscripciones](docs/modulos/m2-inscripciones.md) |
| RF-08 | Al alumno y al profesor, consultar horarios y disponibilidad de aulas. Al profesor, solicitar espacios académicos. Al responsable autorizado, asignarlos previa validación de disponibilidad y aforo. | [Aulas y grupos](docs/modulos/m8-aulas-grupos.md) |
| RF-09 | Al responsable autorizado, programar y publicar exámenes tras validar traslapes y disponibilidad de aula. Al alumno, consultar sus exámenes publicados y, al profesor aplicador, consultar los que tiene asignados. | [Calendario de exámenes](docs/modulos/m5-calendario-examenes.md) |
| RF-10 | Al responsable autorizado, registrar, modificar o desactivar tipos de examen y configurar sus requisitos. Al alumno y al profesor, consultar los tipos activos y los requisitos vigentes. | [Catálogo de exámenes](docs/modulos/m9-catalogo-examenes.md) |
| RF-11 | Al profesor, registrar asistencia y calificaciones de sus grupos dentro de las ventanas aplicables y cerrar sus actas. A Control Escolar, oficializar las actas cerradas. | [Registro de calificaciones](docs/modulos/m6-calificaciones.md) |
| RF-12 | Al alumno, consultar sus calificaciones y solicitar la revisión de una calificación oficial. | [Registro de calificaciones](docs/modulos/m6-calificaciones.md) |

## 4.2 Requerimientos No Funcionales (RNF)

| ID | Atributo | Requerimiento y criterio de verificación | Referencia |
| --- | --- | --- | --- |
| RNF-01 | Seguridad | Las operaciones protegidas requieren sesión válida y permiso sobre la operación y el registro. Verificar que una sesión expirada, un rol sin permiso y una consulta a un expediente ajeno sean rechazados. | [Inicio de sesión](docs/modulos/m1-inicio-sesion.md) y [Autorización](#autenticación-y-autorización) |
| RNF-02 | Protección de credenciales | Las contraseñas deben almacenarse como hashes unidireccionales. En recuperación, la respuesta visible debe ser la misma para un correo registrado y uno desconocido. Verificar el almacenamiento y comparar las respuestas de ambos casos. | [Inicio de sesión](docs/modulos/m1-inicio-sesion.md) |
| RNF-03 | Integridad | Las relaciones entre registros académicos deben conservarse al guardar cambios. Verificar que una calificación corresponda a un alumno inscrito en el grupo y que, con dos confirmaciones simultáneas para el último cupo, se registre como máximo una inscripción. | [Registro de calificaciones](docs/modulos/m6-calificaciones.md) e [Inscripciones](docs/modulos/m2-inscripciones.md) |
| RNF-04 | Trazabilidad y conservación | Los eventos de acceso deben dejar una entrada de bitácora con identificador, fecha y hora, tipo y resultado. Las bajas documentadas de alumnos y profesores deben conservar el historial previo. Verificar los registros consultables después de ejecutar los eventos y las bajas. | [Inicio de sesión](docs/modulos/m1-inicio-sesion.md), [Alumnos](docs/modulos/m1-alumnos.md) y [Profesores](docs/modulos/m3-profesores.md) |
| RNF-05 | Usabilidad | Las operaciones de registro, actualización o baja del padrón docente deben informar el resultado. La consulta de periodos debe distinguir el periodo activo de los históricos. Verificar esos mensajes y estados con los roles que usan cada operación. | [Profesores](docs/modulos/m3-profesores.md) y [Periodos escolares](docs/modulos/m10-periodos-escolares.md) |
| RNF-06 | Rendimiento | Confirmar y guardar una inscripción debe tomar como máximo 2 segundos. Validar disponibilidad e idoneidad de un aula debe tomar menos de 5 segundos. Medir ambas operaciones con la carga y el entorno de prueba que acuerden los módulos responsables. | [Inscripciones](docs/modulos/m2-inscripciones.md) y [Aulas y grupos](docs/modulos/m8-aulas-grupos.md) |
| RNF-07 | Disponibilidad | El servicio de inscripción debe estar disponible durante las ventanas oficiales habilitadas. Verificar el acceso y la confirmación de una inscripción autorizada dentro de la ventana. | [Inscripciones](docs/modulos/m2-inscripciones.md) y [Periodos escolares](docs/modulos/m10-periodos-escolares.md) |
| RNF-08 | Compatibilidad | El flujo de inscripción debe funcionar en versiones actuales de Chrome, Firefox y Edge. Verificar en cada navegador que el alumno pueda consultar la oferta, seleccionar materias y confirmar su inscripción. | [Inscripciones](docs/modulos/m2-inscripciones.md) |

Quedan por acordar la carga, el volumen de datos y el entorno para las pruebas de rendimiento, así como las metas globales de disponibilidad.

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

- [Alumnos](docs/modulos/m1-alumnos.md)
- [Inicio de sesión](docs/modulos/m1-inicio-sesion.md)
- [Inscripciones](docs/modulos/m2-inscripciones.md)
- [Periodos escolares](docs/modulos/m10-periodos-escolares.md)
- [Profesores](docs/modulos/m3-profesores.md)
- [Asignaturas y materias](docs/modulos/m4-asignaturas.md)
- [Calendario de exámenes](docs/modulos/m5-calendario-examenes.md)
- [Aulas y grupos](docs/modulos/m8-aulas-grupos.md)
- [Registro de calificaciones](docs/modulos/m6-calificaciones.md)
- [Catálogo de exámenes](docs/modulos/m9-catalogo-examenes.md)
- [Periodos escolares](docs/modulos/m10-periodos-escolares.md)

## Autenticación y autorización

Inicio de sesión identifica al usuario y gestiona su sesión. Los permisos de operación se determinan por el rol y por las condiciones de cada módulo, como el grupo asignado, el registro propio o una ventana vigente.

| Módulo | Rol documentado | Operaciones y alcance |
|---|---|---|
| [Inicio de sesión](docs/modulos/m1-inicio-sesion.md) | Usuario con cuenta | Iniciar y cerrar sesión, cambiar o recuperar su contraseña. |
| [Alumnos](docs/modulos/m1-alumnos.md) | Control Escolar / Administrador, Alumno | Control Escolar administra expedientes y bajas. El alumno consulta su propio expediente, su historial y constancias, y edita sus datos de contacto y domicilio. |
| [Inscripciones](docs/modulos/m2-inscripciones.md) | Alumno, Administrador / Coordinador | El alumno consulta la oferta, selecciona materias y confirma la inscripción. El responsable administra ventanas, cupos y ajustes. |
| [Periodos escolares](docs/modulos/m10-periodos-escolares.md) | Control Escolar, Profesor, Alumno | Control Escolar administra periodos y ventanas. El profesor consulta fechas de captura. El alumno consulta plazos de inscripción. |
| [Profesores](docs/modulos/m3-profesores.md) | Administrador escolar, Profesor | El administrador gestiona el padrón docente. Cada profesor consulta su perfil y solo puede actualizar los campos autorizados del perfil asociado a su sesión. |
| [Asignaturas y materias](docs/modulos/m4-asignaturas.md) | Alumno, Profesor, Coordinación académica | El alumno consulta el plan y su avance. El profesor consulta información y temarios. Coordinación gestiona asignaturas, seriación y planes de estudio. |
| [Calendario de exámenes](docs/modulos/m5-calendario-examenes.md) | Administrador / Coordinador, Alumno, Profesor aplicador | El responsable programa y publica. El alumno consulta su calendario. El profesor aplicador consulta su calendario de aplicación y la lista de asistencia. |
| [Aulas y grupos](docs/modulos/m8-aulas-grupos.md) | Alumno, Profesor, Administrador / Coordinador | Alumno y profesor consultan disponibilidad y horarios. El profesor solicita espacio. El responsable administra y asigna los espacios. |
| [Registro de calificaciones](docs/modulos/m6-calificaciones.md) | Profesor, Personal de Control Escolar, Alumno | El profesor captura calificaciones y asistencia y cierra actas de sus grupos. Control Escolar oficializa. El alumno consulta sus resultados y solicita revisión. |
| [Catálogo de exámenes](docs/modulos/m9-catalogo-examenes.md) | Personal de Control Escolar, Profesor, Alumno | Profesor y alumno consultan los tipos activos y requisitos. El módulo asigna el alta y los cambios a Control Escolar. La responsabilidad debe conciliarse con Coordinación académica. |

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

Estas convenciones aplican a todos los módulos del Sistema de Control Escolar. El [Formato universal](./docs/architecture/diagrams/FORMATO_UNIVERSAL.md#5-nomenclatura-y-cantidad-de-diagramas) define los patrones, el [registro de módulos](./docs/architecture/diagrams/FORMATO_UNIVERSAL.md#3-identificadores-y-rutas-vigentes) y cómo migrar los nombres existentes.

| Elemento | Convención común |
| --- | --- |
| Identificadores en documentos | `RF-01` para un requisito funcional, `RNF-01` para uno no funcional y `CU-01` para un caso de uso. Cada serie se numera por módulo. |
| Referencias entre módulos | Incluye la clave de texto del módulo y el identificador, como `alumnos/CU-01` o `inicio-sesion/CU-01`. |
| Diagramas | Usa `n0` para el sistema, `n1` para un módulo y `n2` para vistas de detalle. El nombre incluye el ámbito, el tipo y, cuando corresponda, el caso (`cu01`) o el concepto. |
| Archivos | Usa minúsculas, guiones y caracteres sin acentos en los nombres nuevos. Un diagrama comparte nombre base en su fuente `.wsd` y su imagen `.png`. Los documentos usan `.md`. |
| Nombres visibles | Redacta los casos de uso con verbo en infinitivo y usa los términos del [modelo general de actores](#actores-del-sistema) en fichas y diagramas. |

Las fichas y archivos existentes se migran por módulo. Durante la transición, `UC1`, `UC01`, `UC-01` y `CU01` equivalen a `CU-01` únicamente si identifican el mismo caso del mismo módulo.

# Referencias bibliográficas
