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

## 3.2 Exclusiones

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

Los diagramas generales de casos de uso y componentes quedan pendientes de integración.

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

{TODO - tabla de aginacion de permisos roles versus modulos}

# Abreviaturas

# Nomenclaturas

# Referencias bibliográficas
