# Sistema de Control Escolar

## Tabla de contenido

- [Introducción](#i-introducción)
- [Contexto del proyecto](#ii-contexto-del-proyecto)
- [Alcance del proyecto](#iii-alcance-del-proyecto)
- [Requerimientos](#iv-requerimientos)
- [Modelado del sistema](#v-modelado-del-sistema)
- [Índice de módulos](#índice-de-módulos)
- [Autenticación y autorización](#autenticación-y-autorización)
- [Abreviaturas](#abreviaturas)
- [Nomenclaturas](#nomenclaturas)
- [Referencias bibliográficas](#referencias-bibliográficas)

## I. Introducción

El Sistema de Control Escolar es una propuesta académica para organizar la información y los procesos que conectan a alumnos, profesores, Coordinación Académica y Control Escolar. Su objetivo es facilitar la consulta y la gestión de expedientes, oferta académica, inscripciones, evaluaciones y resultados a lo largo de cada periodo escolar.

Este documento presenta el alcance, los requerimientos y el diseño general del sistema. El índice enlaza las fichas que detallan las responsabilidades, reglas y casos de uso de cada módulo.

## II. Contexto del proyecto

El diagrama de contexto muestra el límite del sistema y sus intercambios con el alumnado, el profesorado, la coordinación académica y Control Escolar.

[Fuente PlantUML del diagrama de contexto](./docs/architecture/diagrams/nivel-0-contexto/n0-sistema-contexto.wsd)

![Diagrama de contexto del Sistema de Control Escolar](./docs/architecture/diagrams/nivel-0-contexto/n0-sistema-contexto.png)

### 2.1. ¿Qué problemas busca resolver el proyecto?

El presente sistema de control escolar es una herramienta fundamental para la administración de las actividades académicas de una institución educativa.
En el desarrollo de este proyecto buscamos optimizar la organización de la información, la accesibilidad de sus funciones y la interacción con los usuarios para facilitar los trámites y las consultas académicas.

A partir del análisis de desarrollo de un sistema de control escolar, identificamos la oportunidad de desarrollar una alternativa que integre los principales procesos académicos y administrativos de la institución.

Los problemas identificados abarcan seis áreas.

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

### 2.2. ¿Qué oportunidades busca aprovechar el proyecto?

El desarrollo de este sistema representa una oportunidad para optimizar y modernizar los procesos de gestión escolar mediante la implementación de una plataforma digital centralizada. Buscamos aprovechar las posibilidades que ofrecen las tecnologías de la información para reducir las actividades manuales, evitar la duplicidad de información y facilitar el acceso a los datos académicos y administrativos.

Asimismo, pretendemos mejorar la comunicación y organización entre los distintos actores de la institución, como alumnos, profesores y personal administrativo, mediante herramientas que permitan gestionar de manera más eficiente los periodos escolares, asignaturas, inscripciones, aulas, calendarios y calificaciones.

Finalmente, buscamos establecer una solución modular, organizada y escalable que pueda adaptarse a futuras necesidades, facilitando la incorporación de nuevas funcionalidades y contribuyendo a una administración escolar más eficiente, accesible y confiable.

El análisis exploratorio de la encuesta del proyecto recogió experiencias relacionadas con la navegación desde el celular, la consulta de cupos y horarios, la continuidad de la reinscripción y la localización de información sobre exámenes. Estos testimonios orientan la definición de necesidades. Consulta los [alcances de la evidencia](#referencias-bibliográficas).

## III. Alcance del proyecto

### 3.1 Límites del proyecto

- Centralizar la información escolar en una plataforma modular.
- Gestionar periodos académicos, alumnos, profesores y asignaturas.
- Administrar aulas y calendarios escolares.
- Registrar y consultar calificaciones.
- Gestionar el catálogo de exámenes y los procesos de inscripción.
- Consultar, registrar y actualizar información, y gestionar bajas conforme a los permisos y reglas de conservación de cada módulo.

### 3.2 Exclusiones

- Sustitución integral de plataformas institucionales, trámites oficiales ante dependencias externas y emisión autónoma de documentos con validez oficial.
- Gestión financiera, becas, facturación y contabilidad.
- Impartición de cursos en línea, videoconferencias y aplicaciones móviles nativas.
- Integraciones externas fuera de los requerimientos y migración automatizada de sistemas previos.
- Adquisición o mantenimiento de infraestructura institucional y operación posterior a la entrega académica.

## IV. Requerimientos

Los identificadores de esta sección corresponden al sistema completo. La [documentación de cada módulo](#índice-de-módulos) detalla sus casos de uso, datos y reglas. Los roles administrativos pendientes de conciliación se describen en [Autenticación y autorización](#autenticación-y-autorización).

### 4.1 Requerimientos funcionales (RF)

El sistema debe ofrecer las siguientes funciones dentro del alcance definido. El [diagrama general de casos de uso](#casos-de-uso-del-sistema) muestra los actores que intervienen.

| ID | El sistema debe permitir | Referencia |
| --- | --- | --- |
| RF-01 | Iniciar y cerrar sesión con una cuenta institucional, cambiar la contraseña y solicitar su recuperación desde el correo registrado. | [Inicio de sesión](docs/modulos/m1-inicio-sesion.md) |
| RF-02 | Al personal autorizado, registrar alumnos con matrícula única, consultar y actualizar expedientes y gestionar cambios de estatus. Al alumno, consultar su expediente e historial académico y actualizar los datos de contacto y domicilio permitidos. | [Alumnos](docs/modulos/m1-alumnos.md) |
| RF-03 | Al administrador escolar, registrar, consultar, actualizar y dar de baja profesores. Al profesor, consultar su perfil y actualizar los campos autorizados. | [Profesores](docs/modulos/m3-profesores.md) |
| RF-04 | Al responsable autorizado, gestionar los periodos escolares y las ventanas de captura de calificaciones. Al alumno y al profesor, consultar la información de los periodos según sus permisos. | [Periodos escolares](docs/modulos/m10-periodos-escolares.md) |
| RF-05 | A Coordinación académica, administrar asignaturas, seriaciones y planes de estudio. Al alumno y al profesor, consultar la información curricular que les corresponda. | [Asignaturas y materias](docs/modulos/m4-asignaturas.md) |
| RF-06 | Al alumno, consultar la oferta, seleccionar materias, confirmar su inscripción y consultar el horario resultante. La confirmación debe comprobar la ventana vigente y el cupo disponible. | [Inscripciones](docs/modulos/m2-inscripciones.md) |
| RF-07 | Al responsable autorizado, habilitar o cerrar la ventana de inscripción y gestionar los cupos y ajustes de inscripción. | [Inscripciones](docs/modulos/m2-inscripciones.md) |
| RF-08 | Al alumno y al profesor, consultar horarios y disponibilidad de aulas. Al profesor, solicitar espacios académicos. Al responsable autorizado, asignarlos previa validación de disponibilidad y aforo. | [Aulas y grupos](docs/modulos/m8-aulas-grupos.md) |
| RF-09 | Al responsable autorizado, programar y publicar exámenes tras validar traslapes y disponibilidad de aula. Al alumno, consultar sus exámenes publicados y, al profesor aplicador, consultar los que tiene asignados. | [Calendario de exámenes](docs/modulos/m5-calendario-examenes.md) |
| RF-10 | A Coordinación Académica, registrar, modificar o desactivar tipos de examen y configurar sus requisitos. Al alumno y al profesor, consultar los tipos activos y los requisitos vigentes. | [Catálogo de exámenes](docs/modulos/m9-catalogo-examenes.md) |
| RF-11 | Al profesor, registrar asistencia y calificaciones de sus grupos dentro de las ventanas aplicables y cerrar sus actas. A Control Escolar, oficializar las actas cerradas. | [Registro de calificaciones](docs/modulos/m6-calificaciones.md) |
| RF-12 | Al alumno, consultar sus calificaciones y solicitar la revisión de un resultado oficial. Al profesor, atender la revisión y solicitar una rectificación cuando su dictamen lo justifique. A Control Escolar, resolver la rectificación y registrar la resolución. | [Registro de calificaciones](docs/modulos/m6-calificaciones.md) |

### 4.2 Requerimientos No Funcionales (RNF)

| ID | Atributo | Requerimiento y criterio de verificación | Referencia |
| --- | --- | --- | --- |
| RNF-01 | Seguridad | Las operaciones protegidas requieren sesión válida y permiso sobre la operación y el registro. Verificar que una sesión expirada, un rol sin permiso y una consulta a un expediente ajeno sean rechazados. | [Inicio de sesión](docs/modulos/m1-inicio-sesion.md) y [Autorización](#autenticación-y-autorización) |
| RNF-02 | Protección de credenciales | Las contraseñas deben almacenarse como hashes unidireccionales. En recuperación, la respuesta visible debe ser la misma para un correo registrado y uno desconocido. Verificar el almacenamiento y comparar las respuestas de ambos casos. | [Inicio de sesión](docs/modulos/m1-inicio-sesion.md) |
| RNF-03 | Integridad | Las relaciones entre registros académicos deben conservarse al guardar cambios. Verificar que una calificación corresponda a un alumno inscrito en el grupo y que, con dos confirmaciones simultáneas para el último cupo, se registre como máximo una inscripción. | [Registro de calificaciones](docs/modulos/m6-calificaciones.md) e [Inscripciones](docs/modulos/m2-inscripciones.md) |
| RNF-04 | Trazabilidad y conservación | Los eventos de acceso deben dejar una entrada de bitácora con identificador, fecha y hora, tipo y resultado. Las bajas documentadas de alumnos y profesores deben conservar el historial previo. Las rectificaciones autorizadas conservan el valor anterior y el nuevo, el motivo y el responsable. Verificar los registros consultables después de los eventos, las bajas y las rectificaciones. | [Inicio de sesión](docs/modulos/m1-inicio-sesion.md), [Alumnos](docs/modulos/m1-alumnos.md) [Profesores](docs/modulos/m3-profesores.md) y [Registro de calificaciones](docs/modulos/m6-calificaciones.md) |
| RNF-05 | Usabilidad | Las operaciones de registro, actualización o baja del padrón docente deben informar el resultado. La consulta de periodos debe distinguir el periodo activo de los históricos. Verificar esos mensajes y estados con los roles que usan cada operación. | [Profesores](docs/modulos/m3-profesores.md) y [Periodos escolares](docs/modulos/m10-periodos-escolares.md) |
| RNF-06 | Rendimiento | Confirmar y guardar una inscripción debe tomar como máximo 2 segundos. Validar disponibilidad e idoneidad de un aula debe tomar menos de 5 segundos. Medir ambas operaciones con la carga y el entorno de prueba que acuerden los módulos responsables. | [Inscripciones](docs/modulos/m2-inscripciones.md) y [Aulas y grupos](docs/modulos/m8-aulas-grupos.md) |
| RNF-07 | Disponibilidad | El servicio de inscripción debe estar disponible durante las ventanas oficiales habilitadas. Verificar el acceso y la confirmación de una inscripción autorizada dentro de la ventana. | [Inscripciones](docs/modulos/m2-inscripciones.md) |
| RNF-08 | Compatibilidad | El flujo de inscripción debe funcionar en versiones actuales de Chrome, Firefox y Edge. Verificar en cada navegador que el alumno pueda consultar la oferta, seleccionar materias y confirmar su inscripción. | [Inscripciones](docs/modulos/m2-inscripciones.md) |

Quedan por acordar la carga, el volumen de datos y el entorno para las pruebas de rendimiento, así como las metas globales de disponibilidad.

## V. Modelado del sistema

### 5.1 Diagramas UML (casos de uso, clases, secuencia, etc.)

#### Actores del sistema

El modelo de actores presenta los roles generales y su especialización dentro del sistema.

[Fuente PlantUML del diagrama de actores](./docs/architecture/diagrams/nivel-0-contexto/n0-sistema-actores.wsd)

![Diagrama general de actores del Sistema de Control Escolar](./docs/architecture/diagrams/nivel-0-contexto/n0-sistema-actores.png)

#### Clases del sistema

El diagrama de dominio reúne las clases y relaciones que conectan los módulos del sistema de control escolar.

[Fuente PlantUML del diagrama de clases](./docs/architecture/diagrams/nivel-0-contexto/n0-sistema-dcl.wsd)

![Diagrama general de clases del Sistema de Control Escolar](./docs/architecture/diagrams/nivel-0-contexto/n0-sistema-dcl.png)

#### Casos de uso del sistema

El diagrama agrupa los objetivos principales de los módulos y los actores que los usan. Las responsabilidades con asignación de rol pendiente se muestran como funciones autorizadas. Las diferencias entre módulos se detallan en [Autenticación y autorización](#autenticación-y-autorización).

[Fuente PlantUML del diagrama de casos de uso](./docs/architecture/diagrams/nivel-0-contexto/n0-sistema-dcu.wsd)

![Diagrama general de casos de uso del Sistema de Control Escolar](./docs/architecture/diagrams/nivel-0-contexto/n0-sistema-dcu.png)

#### Componentes del sistema

El modelo identifica los componentes lógicos y las principales dependencias entre módulos. La flecha apunta al módulo del que se consulta información o una regla.

[Fuente PlantUML del diagrama de componentes](./docs/architecture/diagrams/nivel-0-contexto/n0-sistema-dco.wsd)

![Diagrama general de componentes del Sistema de Control Escolar](./docs/architecture/diagrams/nivel-0-contexto/n0-sistema-dco.png)

### 5.2 Interfaz de usuario (mockups, wireframes)

El [wireframe general](docs/architecture/diagrams/nivel-0-contexto/n0-sistema-wireframe.md) muestra el acceso con cuenta institucional, la página de inicio y ejemplos de navegación según el perfil.

## Índice de módulos

- [Módulo 1: Alumnos](docs/modulos/m1-alumnos.md) · Equipo 1. Administra el padrón y el expediente escolar del alumnado.
- [Módulo 2: Inscripciones](docs/modulos/m2-inscripciones.md) · Equipo 2. Gestiona la selección de grupos, los cupos, los traslapes y la confirmación de la inscripción.
- [Módulo 3: Profesores](docs/modulos/m3-profesores.md) · Equipo 3. Administra el padrón docente y la consulta y actualización del perfil propio.
- [Módulo 4: Asignaturas/Materias](docs/modulos/m4-asignaturas.md) · Equipo 4. Gestiona las asignaturas, los planes de estudio y las seriaciones.
- [Módulo 5: Calendario de exámenes](docs/modulos/m5-calendario-examenes.md) · Equipo 5. Programa y publica fechas, horarios y espacios de evaluación.
- [Módulo 6 · Registro de calificaciones](docs/modulos/m6-calificaciones.md) · Equipo 6. Gestiona la asistencia, la captura de resultados y el flujo de actas y revisiones.
- [Módulo 8: Asignación de Aulas](docs/modulos/m8-aulas-grupos.md) · Equipo 5. Gestiona espacios, recursos y disponibilidad para asignarlos sin traslapes ni sobrecupo.
- [Módulo 9 · Catálogo de exámenes](docs/modulos/m9-catalogo-examenes.md) · Equipo 6. Define los tipos de examen y sus requisitos para el calendario y el registro de resultados.
- [Inicio de sesión](docs/modulos/m1-inicio-sesion.md) · Equipo 1. Proporciona autenticación, autorización y gestión de sesiones para todo el SCE.
- [Módulo Periodo](docs/modulos/m10-periodos-escolares.md) · Equipo 2. Administra el ciclo escolar y las ventanas de captura de calificaciones.

Consulta la [asignación de equipos](teams-info.md) y el [registro de claves y rutas](docs/architecture/diagrams/FORMATO_UNIVERSAL.md#3-identificadores-y-rutas-vigentes).

## Autenticación y autorización

Inicio de sesión identifica al usuario y gestiona su sesión. Los permisos de operación se determinan por el rol y por las condiciones de cada módulo, como el grupo asignado, el registro propio o una ventana vigente.

| Módulo | Rol documentado | Operaciones y alcance |
|---|---|---|
| [Inicio de sesión](docs/modulos/m1-inicio-sesion.md) | Usuario con cuenta | Iniciar y cerrar sesión, cambiar o recuperar su contraseña. |
| [Alumnos](docs/modulos/m1-alumnos.md) | Control Escolar / Administrador, Alumno | Control Escolar administra expedientes y bajas. El alumno consulta su propio expediente, su historial y constancias, y edita sus datos de contacto y domicilio. |
| [Inscripciones](docs/modulos/m2-inscripciones.md) | Alumno, Administrador / Coordinador | El alumno consulta la oferta, selecciona materias y confirma la inscripción. El responsable administra la ventana de inscripción, los cupos y los ajustes. |
| [Periodos escolares](docs/modulos/m10-periodos-escolares.md) | Administrador, Profesor, Alumno | El Administrador gestiona los periodos escolares y las ventanas de captura de calificaciones. El profesor y el alumno consultan los periodos según sus permisos. |
| [Profesores](docs/modulos/m3-profesores.md) | Administrador escolar, Profesor | El administrador gestiona el padrón docente. Cada profesor consulta su perfil y solo puede actualizar los campos autorizados del perfil asociado a su sesión. |
| [Asignaturas y materias](docs/modulos/m4-asignaturas.md) | Alumno, Profesor, Coordinación académica | El alumno consulta el plan y su avance. El profesor consulta información y temarios. Coordinación gestiona asignaturas, seriación y planes de estudio. |
| [Calendario de exámenes](docs/modulos/m5-calendario-examenes.md) | Administrador / Coordinador, Alumno, Profesor aplicador | El responsable programa y publica. El alumno consulta su calendario. El profesor aplicador consulta su calendario de aplicación y la lista de asistencia. |
| [Aulas y grupos](docs/modulos/m8-aulas-grupos.md) | Alumno, Profesor, Administrador / Coordinador | Alumno y profesor consultan disponibilidad y horarios. El profesor solicita espacio. El responsable administra y asigna los espacios. |
| [Registro de calificaciones](docs/modulos/m6-calificaciones.md) | Profesor, Personal de Control Escolar, Alumno | El profesor captura calificaciones y asistencia y cierra actas de sus grupos. Control Escolar oficializa. El alumno consulta sus resultados y solicita revisión. El profesor atiende la revisión y puede solicitar rectificación. Control Escolar resuelve la rectificación. |
| [Catálogo de exámenes](docs/modulos/m9-catalogo-examenes.md) | Coordinador académico, Profesor, Alumno | Coordinación Académica administra los tipos de examen y sus requisitos. Profesor y alumno consultan los tipos activos y los requisitos vigentes. |

El perfil docente se vincula a la cuenta por su identificador interno. El profesor puede actualizar su teléfono de contacto si su registro está activo. [Integración con Inicio de sesión](docs/modulos/m1-inicio-sesion.md#integración-con-el-perfil-docente).

**Acuerdos pendientes**

- Conciliar el nombre institucional del «Administrador» de Periodos escolares y de «Administrador / Coordinador» en Inscripciones, Calendario y Aulas. Las fichas distinguen la ventana de inscripción de la ventana de captura de calificaciones.

## Abreviaturas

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

## Nomenclaturas

El [formato universal del proyecto](docs/architecture/diagrams/FORMATO_UNIVERSAL.md) reúne las convenciones de documentación del Sistema de Control Escolar. El [registro de módulos](docs/architecture/diagrams/FORMATO_UNIVERSAL.md#3-identificadores-y-rutas-vigentes) establece sus identificadores, claves y rutas de referencia.

| Elemento | Convención del proyecto |
| --- | --- |
| Requerimientos y casos de uso | Usa `RF-01`, `RNF-01` y `CU-01`. Cada serie empieza en 01 dentro de su ámbito. Los requerimientos generales pertenecen al sistema y los de cada ficha, a su módulo. |
| Referencias cruzadas | Escribe `sistema/RF-01` para un requerimiento general o `<clave-del-módulo>/<ID>` para un elemento de módulo, como `inscripciones/CU-01`. |
| Niveles de diagramación | `n0` representa el sistema completo, `n1` un módulo y `n2` un modelo de detalle, que puede abarcar varios módulos. |
| Nombres de archivos | Usa minúsculas, guiones y nombres sin acentos. Una ficha de módulo sigue `m<N>-<clave>.md`. El nombre del diagrama indica el nivel, el ámbito y el tipo. Añade el caso, como `cu01`, o el concepto cuando corresponda. |
| Extensiones de entrega | Usa `.md` para documentación, `.wsd` para la fuente PlantUML y `.png` para la imagen del diagrama. La fuente y la imagen comparten el nombre base. [Lineamientos del docente](https://github.com/wichis/26b_is1_proyecto-final/issues/83). |
| Actores y casos de uso | Mantén los nombres del [modelo general de actores](#actores-del-sistema) en fichas y diagramas. Nombra cada caso de uso con un verbo en infinitivo y su objeto. |

Los identificadores heredados, como `UC1`, `UC01`, `UC-01` y `CU01`, pueden mapearse a `CU-01` cuando identifican el mismo caso del mismo módulo. Consulta los [patrones por nivel y las reglas de migración](docs/architecture/diagrams/FORMATO_UNIVERSAL.md#5-nomenclatura-y-cantidad-de-diagramas).

## Referencias bibliográficas

- **[Análisis exploratorio de la encuesta SCE](docs/encuesta-sce.md).** Documento de trabajo sobre 194 envíos, basado en respuestas abiertas anonimizadas. Los testimonios describen experiencias y sirven para identificar necesidades de diseño. Su alcance es exploratorio.
- **Documentación de los módulos.** Fuentes del alcance funcional, actores y reglas empleadas en los requerimientos generales. [Índice de módulos](#índice-de-módulos).
- **Lineamientos del proyecto final de Ingeniería de Software I.** Criterios del docente sobre el [README de nivel 0](https://github.com/wichis/26b_is1_proyecto-final/issues/81), la [estructura documental](https://github.com/wichis/26b_is1_proyecto-final/issues/82), la [integración y entrega](https://github.com/wichis/26b_is1_proyecto-final/issues/83) y el [formato de diagramas](https://github.com/wichis/26b_is1_proyecto-final/issues/84).
