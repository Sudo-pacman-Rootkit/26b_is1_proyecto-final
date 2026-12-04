# Proyecto Final

# Tabla de contenido

# I. Introducción

El presente proyecto tiene como finalidad realizar el análisis, especificación y modelado de un sistema de control escolar, como parte de la materia de Ingeniería de Software I.

La propuesta surge de la necesidad de mejorar la organización y administración de los procesos académicos y administrativos de la UAEMéx, considerando las problemáticas que pueden presentarse en la gestión de alumnos, asignaturas, profesores, inscripciones, periodos escolares, grupos, aulas, horarios y registro de calificaciones.

El sistema de control escolar propuesto busca centralizar la información y establecer una organización adecuada de los diferentes procesos que intervienen en la administración académica, mediante la división de sus funcionalidades en módulos relacionados entre sí.

Asimismo, se contempla la participación de distintos usuarios, como alumnos, profesores, coordinadores, personal administrativo, directivos y administradores del sistema, quienes tendrán diferentes responsabilidades y niveles de acceso de acuerdo con las funciones que desempeñan dentro de la institución.

El desarrollo del proyecto comprende la identificación de necesidades, definición de requerimientos funcionales y no funcionales, delimitación del alcance y elaboración de modelos UML que permitan representar el comportamiento, estructura y organización del sistema propuesto.

Es importante mencionar que este proyecto se enfoca exclusivamente en la documentación y especificación del sistema, por lo que no contempla su programación, construcción o implementación.

# II. Contexto del proyecto

{TODO diagrama de contexto del proyecto png}

{TODO diagrama de contexto codigo fuente uml - una referencia}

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

## 3.2 Exclusiones

# IV. Requerimientos

## 4.1 Requerimientos funcionales (RF)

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
- 
- [Módulo 2: Inscripciones](modulos/m2_inscripciones.md)
- 
- [Módulo 4: Asignaturas/Materias](./docs/modulos/m4_asignaturas.md)
- [Módulo 5: Calendario de Exámenes](./modulos/m5_calendarioExs.md)
-
-
- [Módulo 8: Aulas](./modulos/m8_Aulas.md)
- [Módulo Registro de calificaciones (Equipo 6)](./modulos/m8_calificaciones.md)
- [Módulo Catálogo de exámenes (Equipo 6)](./modulos/m9_catalogo_examenes.md)

## Autenticación y autorización

{TODO - tabla de aginacion de permisos roles versus modulos}

# Abreviaturas
- **RF** — Requerimiento Funcional.
- **RNF** — Requerimiento No Funcional.
- **UC** — Caso de Uso (*Use Case*).
- **UML** — Lenguaje Unificado de Modelado (*Unified Modeling Language*).
- **ER** — Entidad-Relación.
- **NP** — No Presentó (ausencia del alumno en una evaluación o periodo).
- **TS** — Título de Suficiencia (examen extraordinario de última instancia).
- **ID** — Identificador único de registro.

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
- **Documentos de módulo:** `modulos/m<N>_<nombre_modulo>.md` en minúsculas con guion bajo (por ejemplo, `m8_calificaciones.md`, `m9_catalogo_examenes.md`).
- **Diagramas de casos de uso del módulo:** `modulos/resources/imgs/<modulo>_casos_uso.png` y su fuente en `modulos/resources/uml/<modulo>/casos_uso.puml`.
- **Diagramas por caso de uso:** `modulos/resources/imgs/<modulo>/uc<NN>_<accion>_<tipo>.png` (tipos: `actividades`, `secuencia`, `componentes`) y fuente `.puml` en `uml/<modulo>/`.
- **Diagramas de estados:** `modulos/resources/imgs/<modulo>/estados_<entidad>.png` y fuente `.puml` en `uml/<modulo>/`.
- **Diagramas generales del equipo en arquitectura:** `docs/architecture/diagrams/e<equipo>_<tema>.uml` y `.png` (por ejemplo, `e6_clases_calificaciones_catalogo.png`, `e6_er_calificaciones_catalogo.png`).
- **Requerimientos:** `RF-01`, `RF-02`… para funcionales; `RNF-01`, `RNF-02`… para no funcionales.
- **Casos de uso:** `UC-01`, `UC-02`… dentro de cada módulo.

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
| [`n0-sistema-actores.wsd`](./docs/architecture/diagrams/nivel-0-contexto/n0-sistema-actores.wsd) | Modelo de actores de todo el sistema. |
| [`n1-m6-calificaciones-dse-cu03.wsd`](./docs/architecture/diagrams/nivel-1-modulos/n1-m6-calificaciones-dse-cu03.wsd) | Secuencia del caso `UC03`, Cerrar acta, en Calificaciones. |
| [`n2-m6-m9-datos.wsd`](./docs/architecture/diagrams/nivel-2-especiales/n2-m6-m9-datos.wsd) | Modelo de datos compartido entre Calificaciones y Catálogo de exámenes. |

Usa los nombres del modelo general de actores para los roles compartidos. Por ejemplo, escribe **Profesor** de forma consistente en fichas y diagramas. Conserva las especializaciones documentadas, como **Profesor aplicador**, cuando el modelo distinga el rol. Nombra los casos de uso con un verbo en infinitivo y su objeto, como **Registrar profesor**. Usa un mismo término para cada concepto compartido en casos de uso, diagramas y diccionario de datos.

# Referencias bibliográficas
