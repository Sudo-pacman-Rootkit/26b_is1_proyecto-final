# Módulo 4: Asignaturas/Materias

> Equipo 4

---

# Tabla de contenido

- [Resumen](#resumen)
- [Definición de una asignatura o materia](#definición-de-una-asignatura-o-materia)
- [Objetivo y Alcance](#objetivo-y-alcance)
- [Requerimientos funcionales](#requerimientos-funcionales)
- [Actores](#actores)
- [Diagrama de casos de uso](#diagrama-de-casos-de-uso)
- [Diagrama de componentes](#diagrama-de-componentes)
- [Diagrama de actividades](#diagrama-de-actividades)
- [Diagrama de secuencia](#diagrama-de-secuencia)
- [Diagrama de estados](#diagrama-de-estados)
- [Diagrama de clases](#diagrama-de-clases)
- [Glosario y Abreviaturas](#glosario-y-abreviaturas)
- [Requerimientos No funcionales](#requerimientos-no-funcionales)

---

# Resumen

El módulo de **Asignaturas/Materias** permite consultar y administrar la información académica de las unidades de aprendizaje de un programa educativo, incluyendo el mapa curricular, el avance curricular, las asignaturas sugeridas para el siguiente periodo y la información propia de cada asignatura.

También permite mantener la estructura académica del plan de estudios mediante el registro y modificación de asignaturas, la definición de sus datos académicos, su seriación y la asociación de su temario o programa de estudios.

# Definición de una asignatura o materia

Una **asignatura**, **materia** o **unidad de aprendizaje (U.A.)** es una unidad académica que forma parte del plan de estudios de un programa educativo.

**Ejemplo:** Álgebra Lineal y Ensambladores son asignaturas pertenecientes al programa educativo de Ingeniería en Computación (ICO-F19).

Cada asignatura posee información que permite identificarla, conocer su carga académica y ubicarla dentro de la estructura curricular. Los programas de estudio institucionales muestran de manera recurrente datos como la clave, el nombre de la unidad de aprendizaje, las horas teóricas y prácticas, los créditos, el carácter, el tipo, el periodo escolar, el área curricular, el núcleo de formación y la seriación.

**Datos y metadatos principales de una asignatura**

| Dato | Tipo conceptual | Descripción | Regla o condición |
|---|---|---|---|
| **Clave** | Texto | Identificador institucional de la unidad de aprendizaje. | Debe identificar de forma única a la asignatura dentro del catálogo correspondiente. |
| **Nombre** | Texto | Nombre oficial de la asignatura o unidad de aprendizaje. | Es obligatorio. |
| **Horas teóricas** | Número entero | Horas destinadas al desarrollo teórico de la asignatura. | Deben ser iguales o mayores que cero. |
| **Horas prácticas** | Número entero | Horas destinadas a actividades prácticas. | Deben ser iguales o mayores que cero. |
| **Total de horas** | Número entero | Carga horaria total de la unidad de aprendizaje. | Debe ser consistente con las horas teóricas y prácticas registradas. |
| **Créditos** | Número entero | Valor académico asignado a la unidad de aprendizaje. | Debe corresponder al valor definido en el plan de estudios. |
| **Carácter** | Catálogo | Clasificación de la asignatura. **Ejemplo:** Obligatoria u optativa. | Debe pertenecer a los valores definidos por el plan. |
| **Tipo** | Catálogo | Forma académica de la unidad de aprendizaje. **Ejemplo:** Curso, taller o curso-taller. | Debe corresponder a un tipo válido. |
| **Periodo escolar** | Catálogo | Periodo del plan en el que se ubica la asignatura. **Ejemplo:** Séptimo u Octavo. | Debe corresponder a la estructura del plan de estudios. |
| **Área curricular** | Catálogo | Área académica o disciplinaria a la que pertenece la asignatura. **Ejemplo:** Ciencias Sociales y Humanidades. | Debe estar definida dentro del programa educativo. |
| **Núcleo de formación** | Catálogo | Clasificación de la asignatura dentro del plan. **Ejemplo:** Básico, sustantivo o integral. | Debe pertenecer a los núcleos definidos por el plan. |
| **U.A. antecedente** | Referencia a asignatura | Unidad de aprendizaje que antecede a otra dentro de una relación de seriación. | Puede no existir. |
| **U.A. consecuente** | Referencia a asignatura | Unidad de aprendizaje relacionada como continuación dentro de la seriación. | Puede no existir. |
| **Formación común** | Relación / catálogo | Indica si la unidad de aprendizaje es compartida con otros programas educativos. | Puede no aplicar. |
| **Espacio académico** | Relación / catálogo | Espacio académico en el que la unidad de aprendizaje puede impartirse. | Una asignatura puede estar disponible en más de un espacio académico. |
| **Estado** | Estado | Indica si la asignatura se encuentra activa o inactiva dentro del catálogo. | Una asignatura inactiva conserva su información histórica. |

> **Nota:** Grupo, aula, horario, docente asignado y modalidad de impartición corresponden a la oferta de una asignatura en un periodo determinado y no a la definición base de la materia. **Por esta razón, estos datos no se contemplan dentro de la definición principal de una asignatura en este módulo.**

# Objetivo y Alcance

El objetivo del módulo es facilitar la consulta y administración de la información académica de las asignaturas y su relación con el plan de estudios.

El módulo contempla:

- Consulta del mapa curricular.
- Consulta del avance curricular.
- Consulta de asignaturas sugeridas para el siguiente periodo.
- Consulta de información de las asignaturas.
- Búsqueda y filtrado de asignaturas.
- Consulta del temario o programa de una asignatura.
- Registro y modificación de asignaturas.
- Activación o desactivación de asignaturas.
- Definición de datos académicos y seriación.
- Gestión del plan de estudios y mapa curricular.
- Registro del temario o programa de una asignatura.

# Requerimientos funcionales

| ID | Requerimiento |
|---|---|
| **RF-01** | El sistema deberá permitir al alumno consultar el mapa curricular de su programa educativo. |
| **RF-02** | El sistema deberá permitir al alumno consultar su avance curricular mediante el estado de las asignaturas de su plan de estudios. |
| **RF-03** | El sistema deberá mostrar al alumno las asignaturas sugeridas para el siguiente periodo. |
| **RF-04** | El sistema deberá permitir consultar la información académica de una asignatura. |
| **RF-05** | El sistema deberá permitir buscar y filtrar asignaturas utilizando criterios disponibles, como clave, nombre, periodo escolar, área curricular, núcleo o carácter. |
| **RF-06** | El sistema deberá permitir al alumno y al docente consultar el temario o programa de una asignatura. |
| **RF-07** | El sistema deberá permitir al coordinador de la carrera registrar una asignatura. |
| **RF-08** | El sistema deberá permitir al coordinador de la carrera modificar la información de una asignatura. |
| **RF-09** | El sistema deberá permitir al coordinador de la carrera activar o desactivar una asignatura sin eliminar su información histórica. |
| **RF-10** | El sistema deberá permitir al coordinador definir los datos académicos de una asignatura, como horas teóricas, horas prácticas, créditos, carácter, tipo, área curricular, núcleo y periodo escolar. |
| **RF-11** | El sistema deberá permitir al coordinador definir la seriación de las asignaturas. |
| **RF-12** | El sistema deberá permitir al coordinador gestionar la organización de las asignaturas dentro del plan de estudios y mapa curricular. |
| **RF-13** | El sistema deberá permitir al coordinador registrar el archivo o enlace institucional correspondiente al temario o programa de estudios de una asignatura. |

# Actores

| Actor | ¿Qué representa? | Funciones dentro del módulo |
|---|---|---|
| **Alumno** | Estudiante inscrito en un programa educativo. | Consulta el mapa curricular, su avance curricular, asignaturas sugeridas, información académica de las materias y temarios. |
| **Docente** | Personal académico encargado de impartir una o más asignaturas. | Consulta la información académica y el temario o programa de las asignaturas. |
| **Coordinador de la carrera** | Responsable académico de supervisar y mantener la estructura curricular del programa educativo. | Registra y modifica asignaturas, administra su estado, define datos académicos y seriación, organiza el plan de estudios y registra temarios o enlaces institucionales. |

# Diagrama de casos de uso

Representa las funciones principales del módulo y los actores que interactúan con ellas.

**Código fuente:** [Archivo UML del diagrama de casos de uso](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dcu.wsd)

![Diagrama de casos de uso del Módulo 4: Asignaturas/Materias](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dcu.png)


# Diagrama de componentes

El diagrama representa la organización de los componentes del módulo de Asignaturas/Materias, sus responsabilidades y las relaciones entre ellos. Incluye las funciones de consulta académica, administración de asignaturas, gestión curricular y gestión de temarios.

**Código fuente:** [Diagrama de componentes del Módulo 4](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco.wsd)

![Diagrama de componentes - Módulo 4: Asignaturas/Materias](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco.png)

# Diagrama de actividades

Representa el flujo de acciones y decisiones de cada funcionalidad. Se muestra un diagrama por cada caso de uso.

Los flujos de los diagramas de actividades parten del **Menú principal** y desde ahí se accede al **Panel de Asignaturas/Materias** antes de seleccionar la funcionalidad correspondiente. Se considera que el actor cuenta con una sesión autenticada; la autenticación pertenece al **Módulo de Inicio de Sesión**.

## Alumno

### CU-01: Consultar mapa curricular

El alumno accede al módulo desde el menú principal y consulta la organización de las asignaturas correspondiente a su plan de estudios.

**Código fuente:** [Diagrama de actividades CU-01](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu01.wsd)

![Diagrama de actividades - CU-01: Consultar mapa curricular](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu01.png)

### CU-02: Consultar avance curricular

El alumno consulta su avance curricular a partir del plan de estudios, las asignaturas acreditadas y las asignaturas inscritas.

**Código fuente:** [Diagrama de actividades CU-02](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu02.wsd)

![Diagrama de actividades - CU-02: Consultar avance curricular](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu02.png)

### CU-03: Consultar asignaturas sugeridas

El alumno consulta las asignaturas que puede considerar para el siguiente periodo de acuerdo con su trayectoria y las relaciones de seriación.

**Código fuente:** [Diagrama de actividades CU-03](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu03.wsd)

![Diagrama de actividades - CU-03: Consultar asignaturas sugeridas](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu03.png)

### CU-05: Buscar y filtrar asignaturas

El alumno busca asignaturas mediante los criterios disponibles y puede ajustar los filtros para refinar los resultados.

**Código fuente:** [Diagrama de actividades CU-05](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu05.wsd)

![Diagrama de actividades - CU-05: Buscar y filtrar asignaturas](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu05.png)

## Alumno y Docente

### CU-04: Consultar información de asignatura

El alumno o docente consulta la información académica registrada de una asignatura seleccionada.

**Código fuente:** [Diagrama de actividades CU-04](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu04.wsd)

![Diagrama de actividades - CU-04: Consultar información de asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu04.png)

### CU-06: Consultar temario de asignatura

El alumno o docente consulta el archivo o enlace institucional del temario asociado a una asignatura.

**Código fuente:** [Diagrama de actividades CU-06](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu06.wsd)

![Diagrama de actividades - CU-06: Consultar temario de asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu06.png)

## Coordinador de la carrera 

### CU-07: Registrar asignatura

**Código fuente:** [Diagrama de actividades CU-07](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu07.wsd)

![Diagrama de actividades - CU-07: Registrar asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu07.png)

### CU-08: Modificar asignatura

**Código fuente:** [Diagrama de actividades CU-08](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu08.wsd)

![Diagrama de actividades - CU-08: Modificar asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu08.png)

### CU-09: Activar o desactivar asignatura

**Código fuente:** [Diagrama de actividades CU-09](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu09.wsd)

![Diagrama de actividades - CU-09: Activar o desactivar asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu09.png)

### CU-10: Definir datos académicos

**Código fuente:** [Diagrama de actividades CU-10](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu10.wsd)

![Diagrama de actividades - CU-10: Definir datos académicos](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu10.png)

### CU-11: Definir seriación

**Código fuente:** [Diagrama de actividades CU-11](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu11.wsd)

![Diagrama de actividades - CU-11: Definir seriación](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu11.png)

### CU-12: Gestionar plan de estudios y mapa curricular

**Código fuente:** [Diagrama de actividades CU-12](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu12.wsd)

![Diagrama de actividades - CU-12: Gestionar plan de estudios y mapa curricular](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu12.png)

### CU-13: Registrar temario de asignatura

**Código fuente:** [Diagrama de actividades CU-13](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu13.wsd)

![Diagrama de actividades - CU-13: Registrar temario de asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu13.png)


### CU-07: Registrar asignatura

El coordinador registra una nueva asignatura después de validar los datos requeridos y comprobar que su clave no esté duplicada.

**Código fuente:** [Diagrama de actividades CU-07](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu07.wsd)

![Diagrama de actividades - CU-07: Registrar asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu07.png)

### CU-08: Modificar asignatura

El coordinador modifica la información general de una asignatura existente conservando sus relaciones y antecedentes no modificados.

**Código fuente:** [Diagrama de actividades CU-08](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu08.wsd)

![Diagrama de actividades - CU-08: Modificar asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu08.png)

### CU-09: Activar o desactivar asignatura

El coordinador cambia el estado de una asignatura sin eliminar su información histórica.

**Código fuente:** [Diagrama de actividades CU-09](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu09.wsd)

![Diagrama de actividades - CU-09: Activar o desactivar asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu09.png)

### CU-10: Definir datos académicos

El coordinador define y valida la carga y clasificación académica de una asignatura.

**Código fuente:** [Diagrama de actividades CU-10](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu10.wsd)

![Diagrama de actividades - CU-10: Definir datos académicos](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu10.png)

### CU-11: Definir seriación

El coordinador establece las relaciones de antecedente o consecuente entre asignaturas y el sistema valida su consistencia.

**Código fuente:** [Diagrama de actividades CU-11](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu11.wsd)

![Diagrama de actividades - CU-11: Definir seriación](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu11.png)

### CU-12: Gestionar plan de estudios y mapa curricular

El coordinador organiza las asignaturas dentro del plan de estudios y actualiza la estructura del mapa curricular.

**Código fuente:** [Diagrama de actividades CU-12](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu12.wsd)

![Diagrama de actividades - CU-12: Gestionar plan de estudios y mapa curricular](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu12.png)

### CU-13: Registrar temario de asignatura

El coordinador registra el archivo o enlace institucional del temario y lo asocia con la asignatura correspondiente.

**Código fuente:** [Diagrama de actividades CU-13](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu13.wsd)

![Diagrama de actividades - CU-13: Registrar temario de asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu13.png)
# Diagrama de secuencia


Cada secuencia usa el identificador del caso de uso en la ficha.

### CU-01: Consultar mapa curricular

[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu01.wsd)

![Secuencia CU-01: Consultar mapa curricular](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu01.png)

### CU-02: Consultar avance curricular

[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu02.wsd)

![Secuencia CU-02: Consultar avance curricular](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu02.png)

### CU-03: Consultar asignaturas sugeridas

[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu03.wsd)

![Secuencia CU-03: Consultar asignaturas sugeridas](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu03.png)

### CU-04: Consultar información de asignatura

[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu04.wsd)

![Secuencia CU-04: Consultar información de asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu04.png)

### CU-05: Buscar y filtrar asignaturas

[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu05.wsd)

![Secuencia CU-05: Buscar y filtrar asignaturas](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu05.png)

### CU-06: Consultar temario de asignatura

[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu06.wsd)

![Secuencia CU-06: Consultar temario de asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu06.png)

### CU-07: Registrar asignatura

[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu07.wsd)

![Secuencia CU-07: Registrar asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu07.png)

### CU-08: Modificar asignaturas

[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu08.wsd)

![Secuencia CU-08: Modificar asignaturas](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu08.png)

### CU-09: Activar/desactivar asignatura

[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu09.wsd)

![Secuencia CU-09: Activar/desactivar asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu09.png)

### CU-10: Definir datos académicos

[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu10.wsd)

![Secuencia CU-10: Definir datos académicos](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu10.png)

### CU-11: Definir seriación

[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu11.wsd)

![Secuencia CU-11: Definir seriación](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu11.png)

### CU-12: Gestionar plan de estudios y mapa curricular

[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu12.wsd)

![Secuencia CU-12: Gestionar plan de estudios y mapa curricular](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu12.png)

### CU-13: Registrar temario asignatura

[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu13.wsd)

![Secuencia CU-13: Registrar temario asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu13.png)

# Diagrama de estados

CU-09 permite activar o desactivar una asignatura conservando su información histórica.

[Fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-des-asignatura.wsd)

![Estados de la asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-des-asignatura.png)

# Diagrama de clases

**Modelo de dominio de M4 para integrar al diagrama general.** Una `Asignatura` identifica la materia del catálogo. `AsignaturaPlan` describe cómo se cursa esa materia dentro de un plan. Esta distinción permite compartir una materia entre programas, conservar una sola clave institucional y cambiar su ubicación en un plan sin afectar los demás.

[Código fuente del diagrama de clases de M4](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dcl.wsd)

![Clases de M4 con atributos, relaciones y multiplicidades del catálogo y del plan](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dcl.png)

**Cómo leer las relaciones**

- Cada `PlanEstudios` corresponde a un programa educativo. Cada `AsignaturaPlan` pertenece a un único plan y apunta a una única asignatura. La pareja plan–asignatura identifica una incorporación al plan. El mapa curricular se obtiene al ordenar esas incorporaciones por periodo y mostrar sus relaciones de seriación (CU-01 y CU-12).
- Una materia del plan puede tener cero o varios antecedentes y ser antecedente de otras. La flecha va de la materia que exige el requisito hacia la que debe acreditarse primero. Se propone validar en CU-11 que ambos extremos pertenezcan al mismo plan y que la relación sea única, sin autorreferencias ni ciclos.
- La carga y clasificación se modelan en `AsignaturaPlan` porque se validan contra el plan (CU-04 y CU-10). El periodo curricular expresa una posición como «séptimo». El periodo escolar de Inscripciones identifica una convocatoria o ciclo concreto. La formación común se reconoce cuando una materia figura en planes de programas distintos.
- M4 conserva la asignatura al desactivarla (CU-09). Una materia puede tener varios espacios académicos y, para CU-06 y CU-13, una referencia de temario vigente. Un espacio académico es una unidad donde puede impartirse la materia. Aulas gestiona la disponibilidad de salones.

**Puntos de integración para los demás equipos**

| Módulo | Datos que se intercambian con M4 | Uso en el modelo general |
|---|---|---|
| Alumnos | Aporta el identificador del alumno y el plan asociado. | Vincular la trayectoria con `PlanEstudios` para CU-01–CU-03. |
| Inscripciones | Aporta las asignaturas inscritas del alumno y el periodo de la inscripción. Consume el catálogo y los antecedentes por plan. | Enlazar la oferta con `Asignatura` y consultar los prerrequisitos en `AsignaturaPlan`, nombre ya utilizado en la secuencia de Inscripciones. |
| Registro de Calificaciones | Aporta el resultado oficial de acreditación por alumno y asignatura. | M4 cruza los resultados con las materias del plan para calcular avance y sugerencias (CU-02–CU-03). En el modelo de E6, la calificación pertenece a un alumno y un acta. El acta identifica el grupo que permite llegar a la asignatura. |
| Calendario de exámenes | Su clase externa `ReferenciaAsignatura` apunta a la materia de un examen. | Vincularla con `Asignatura`. Calendario usa UUID y M4 propone un entero. Ambos equipos deben acordar el tipo de `idAsignatura` al integrar. |
| Aulas / Grupos y Profesores | La oferta de un grupo referencia la asignatura del catálogo. | Grupo, aula, horario y profesor asignado se relacionan con la impartición en un periodo. |

Para conciliar el modelo entre equipos se proponen `idAsignatura` e `idPlan` como identificadores numéricos compartidos y `clave` como identificador institucional del catálogo. Las clases y multiplicidades de esta vista son la propuesta de M4 para esa integración.

# Glosario y Abreviaturas

| Término | Definición |
|---|---|
| **Asignatura / Materia / U.A.** | Unidad de aprendizaje que forma parte del plan de estudios de un programa educativo. |
| **Programa educativo** | Carrera o programa académico al que pertenece un plan de estudios. |
| **Plan de estudios** | Estructura académica que define y organiza las unidades de aprendizaje de un programa educativo. |
| **Mapa curricular** | Representación de las asignaturas que integran un plan de estudios y su organización por periodos. |
| **Seriación** | Relación académica que establece una secuencia entre determinadas unidades de aprendizaje. |
| **Carga académica** | Conjunto de horas y créditos asociados a una unidad de aprendizaje. |
| **Carácter** | Clasificación de una asignatura, por ejemplo obligatoria u optativa. |
| **Tipo** | Forma académica de una unidad de aprendizaje, por ejemplo curso, taller o curso-taller. |
| **Área curricular** | Área académica o disciplinaria a la que pertenece una asignatura. |
| **Núcleo de formación** | Clasificación de una unidad de aprendizaje dentro de los núcleos básico, sustantivo o integral. |
| **Periodo escolar** | Periodo del plan de estudios en el que se ubica una asignatura, por ejemplo Séptimo u Octavo. |
| **Temario / Programa de estudios** | Documento institucional que contiene la identificación, objetivos, contenidos y organización de una unidad de aprendizaje. |
| **Avance curricular** | Progreso del alumno dentro de su plan de estudios de acuerdo con el estado de sus asignaturas. |
| **Asignatura sugerida** | Materia que puede recomendarse al alumno para un periodo posterior de acuerdo con su situación académica y el plan de estudios. |
| **RF** | Requerimiento funcional. |
| **RNF** | Requerimiento no funcional. |
| **UC** | Caso de uso (*Use Case*). |
| **UML** | Lenguaje Unificado de Modelado (*Unified Modeling Language*). |

# Requerimientos No funcionales

| ID | Categoría | Requerimiento |
|---|---|---|
| **RNF-01** | Usabilidad | La información de las asignaturas y del mapa curricular deberá presentarse de forma clara y comprensible para los usuarios. |
| **RNF-02** | Rendimiento | Las consultas, búsquedas y filtros de asignaturas deberán responder en un tiempo adecuado bajo condiciones normales de uso. |
| **RNF-03** | Seguridad | El sistema deberá restringir las funciones de modificación del catálogo y del plan de estudios a usuarios autorizados. |
| **RNF-04** | Integridad | El sistema deberá conservar la consistencia de la información académica al modificar asignaturas, seriaciones o el plan de estudios. |
| **RNF-05** | Disponibilidad | La información de las asignaturas deberá estar disponible para consulta durante los periodos en que los usuarios requieran acceder al sistema. |
| **RNF-06** | Mantenibilidad | La estructura del módulo deberá permitir actualizar asignaturas, planes de estudio y temarios sin afectar innecesariamente otros módulos. |
