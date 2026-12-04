# Módulo 4: Asignaturas/Materias

> Equipo 4

---

# Tabla de contenido

- [Resumen](#resumen)
- [Definición de una asignatura o materia](#definición-de-una-asignatura-o-materia)
- [Objetivo y alcance](#objetivo-y-alcance)
- [Requerimientos funcionales](#requerimientos-funcionales)
- [Actores](#actores)
- [Roles y permisos](#roles-y-permisos)
- [Diagrama de contexto](#diagrama-de-contexto)
- [Diagrama de casos de uso](#diagrama-de-casos-de-uso)
- [Diagrama de componentes](#diagrama-de-componentes)
- [Diagrama de actividades](#diagrama-de-actividades)
- [Diagrama de secuencia](#diagrama-de-secuencia)
- [Diagrama de estados](#diagrama-de-estados)
- [Diagrama de clases](#diagrama-de-clases)
- [Diccionario de datos](#diccionario-de-datos)
- [Catálogos](#catálogos)
- [Glosario y abreviaturas](#glosario-y-abreviaturas)
- [Requerimientos no funcionales](#requerimientos-no-funcionales)

---

# Resumen

El módulo de **Asignaturas/Materias** permite consultar y administrar las asignaturas de los planes de estudio. Facilita el seguimiento académico del alumno y la gestión de la información curricular.

# Definición de una asignatura o materia

Una **asignatura**, **materia** o **unidad de aprendizaje (U.A.)** es una unidad académica que forma parte del plan de estudios de un programa educativo.

**Ejemplo:** Ingeniería de software I forma parte de Ingeniería en Computación, plan ICO-F19. Su [programa oficial](https://fi.uaemex.mx/portal/docs/coordinaciones/ICO/planF19/Periodo_5/INGENIERIA_DE_SOFTWARE_I.pdf) permite comprobar sus datos académicos.

Cada asignatura posee información que permite identificarla, conocer su carga académica y ubicarla dentro de la estructura curricular. Los programas de estudio institucionales muestran de manera recurrente datos como la clave, el nombre de la unidad de aprendizaje, las horas teóricas y prácticas, los créditos, el carácter, el tipo, el semestre, el área curricular, el núcleo de formación y la seriación.

**Datos y metadatos principales de una asignatura**

| Dato | Tipo conceptual | Descripción | Regla o condición |
|---|---|---|---|
| **Clave** | Texto | Identificador institucional de la unidad de aprendizaje. | Debe identificar de forma única a la asignatura dentro del catálogo correspondiente. |
| **Nombre** | Texto | Nombre oficial de la asignatura o unidad de aprendizaje. | Es obligatorio. |
| **Horas teóricas** | Número entero | Horas destinadas al desarrollo teórico de la asignatura. | Deben ser iguales o mayores que cero. |
| **Horas prácticas** | Número entero | Horas destinadas a actividades prácticas. | Deben ser iguales o mayores que cero. |
| **Total de horas** | Número entero | Carga horaria total de la unidad de aprendizaje. | Debe ser consistente con las horas teóricas y prácticas registradas. |
| **Créditos** | Número entero | Valor académico asignado a la unidad de aprendizaje. | Debe corresponder al valor definido en el plan de estudios. |
| **Carácter** | Enumeración CaracterAsignatura | Clasificación de la asignatura. **Ejemplo:** Obligatoria u optativa. | Debe pertenecer a los valores definidos por el plan. |
| **Tipo** | Referencia a TipoUnidadAprendizaje | Forma académica de la unidad de aprendizaje. **Ejemplo:** curso, taller o curso-laboratorio. | Debe corresponder a un tipo válido. |
| **Semestre** | INT | Posición numérica de la asignatura en el plan. **Ejemplo:** 5. | Debe ser mayor que cero y no superar el número de semestres del plan; puede quedar sin ubicación fija si el plan lo permite. |
| **Área curricular** | Referencia a AreaCurricular | Área académica o disciplinaria a la que pertenece la asignatura. **Ejemplo:** Ciencias Sociales y Humanidades. | Debe estar definida dentro del programa educativo. |
| **Núcleo de formación** | Referencia a NucleoFormacion | Clasificación de la asignatura dentro del plan. **Ejemplo:** Básico, sustantivo o integral. | Debe pertenecer a los núcleos definidos por el plan. |
| **U.A. antecedente** | Referencia a asignatura | Unidad de aprendizaje que antecede a otra dentro de una relación de seriación. | Puede no existir. |
| **U.A. consecuente** | Referencia a asignatura | Unidad de aprendizaje relacionada como continuación dentro de la seriación. | Puede no existir. |
| **Formación común** | Relación entre planes | Indica si la unidad de aprendizaje es compartida con otros programas educativos. | Puede no aplicar. |
| **Espacio académico** | Relación / catálogo | Espacio académico en el que la unidad de aprendizaje puede impartirse. | Una asignatura puede estar disponible en más de un espacio académico. |
| **Estado** | Enumeración EstadoAsignatura | Indica si la asignatura se encuentra activa o inactiva dentro del catálogo. | Una asignatura inactiva conserva su información histórica. |

> **Nota:** Grupo, aula, horario, Profesor asignado y modalidad de impartición corresponden a la oferta de una asignatura en un periodo determinado y no a la definición base de la materia. **Por esta razón, estos datos no se contemplan dentro de la definición principal de una asignatura en este módulo.**

# Objetivo y alcance

El objetivo del módulo es facilitar la consulta y administración de las asignaturas y sus datos dentro de cada plan de estudios.

El mapa curricular muestra cómo se distribuyen las asignaturas por semestre; la seriación expresa las relaciones de antecedente y consecuente. El avance curricular y las sugerencias usan ese plan junto con inscripciones y acreditaciones oficiales. Una sugerencia orienta la planeación del alumno y no equivale a una inscripción autorizada.

El módulo obtiene la identidad y el programa del alumno desde **Alumnos**, la situación de inscripción desde **Inscripciones**, las acreditaciones desde **Calificaciones** y el ciclo vigente desde **Periodos escolares**. La oferta de grupos, profesores, aulas y horarios corresponde a otros módulos; este módulo conserva la definición curricular de la asignatura. Estos intercambios son dependencias de diseño y requieren acordar identificadores e interfaces con los equipos responsables.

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

Cada requerimiento corresponde al caso de uso con el mismo número. La sesión y el ámbito autorizado se validan antes de ejecutar la función.

| ID | Caso de uso | Requerimiento |
|---|---|---|
| RF-01 | CU-01 Consultar mapa curricular | Consultar el mapa curricular del plan asociado al alumno o de un plan autorizado para Profesor y Coordinador académico. |
| RF-02 | CU-02 Consultar avance curricular | Calcular una sola vez los créditos de cada asignatura acreditada del plan; conciliar resultados no acreditados y reinscripciones e informar cuando falten datos. |
| RF-03 | CU-03 Consultar asignaturas sugeridas | Mostrar opciones del plan para el siguiente periodo escolar, excluyendo las acreditadas o inscritas y respetando estado y seriación, sin realizar una inscripción. |
| RF-04 | CU-04 Consultar información de asignatura | Consultar la identificación y los datos académicos de una asignatura de un plan autorizado. |
| RF-05 | CU-05 Buscar y filtrar asignaturas | Buscar y filtrar asignaturas por clave, nombre, semestre, área, núcleo o carácter. |
| RF-06 | CU-06 Consultar temario de asignatura | Consultar el temario vigente de una asignatura o informar cuando el recurso no esté disponible. |
| RF-07 | CU-07 Registrar asignatura | Registrar una asignatura con clave única y datos obligatorios válidos. |
| RF-08 | CU-08 Modificar asignatura | Modificar una asignatura existente sin alterar relaciones ajenas al cambio. |
| RF-09 | CU-09 Activar o desactivar asignatura | Activar o desactivar una asignatura sin eliminar sus referencias históricas. |
| RF-10 | CU-10 Definir datos académicos | Seleccionar un plan y una asignatura incorporada; validar autorización y definir en `AsignaturaPlan` horas, créditos, carácter, tipo, área, núcleo y semestre. |
| RF-11 | CU-11 Definir seriación | Definir la seriación entre asignaturas del mismo plan, sin duplicados, autorreferencias ni ciclos. |
| RF-12 | CU-12 Gestionar plan de estudios y mapa curricular | Organizar incorporaciones por semestre; editar borradores o preparar una nueva versión del plan vigente sin eliminar referencias históricas. |
| RF-13 | CU-13 Registrar temario de asignatura | Registrar un archivo o enlace institucional; conservar versiones anteriores y permitir solo una vigente por asignatura. |

# Actores

| Actor | ¿Qué representa? | Funciones dentro del módulo |
|---|---|---|
| **Alumno** | Estudiante inscrito en un programa educativo. | Consulta el mapa de su plan, su avance, asignaturas sugeridas, información académica y temarios. |
| **Profesor** | Personal académico encargado de impartir una o más asignaturas. | Consulta mapas de planes autorizados, busca asignaturas y consulta sus datos y temarios. |
| **Coordinador académico** | Responsable académico de supervisar y mantener la estructura curricular del programa educativo. | Consulta mapas y asignaturas de sus programas autorizados; registra y modifica asignaturas, administra su estado, define datos y seriación, organiza planes y registra temarios. |

# Roles y permisos

La siguiente tabla indica qué actores pueden ejecutar cada caso de uso dentro del módulo de Asignaturas/Materias. **Permitido** indica autorización para la función; **No permitido** indica que el actor no puede ejecutarla.

| Caso de uso | Alumno | Profesor | Coordinador académico |
|---|---|---|---|
| CU-01 Consultar mapa curricular | Permitido | Permitido | Permitido |
| CU-02 Consultar avance curricular | Permitido | No permitido | No permitido |
| CU-03 Consultar asignaturas sugeridas | Permitido | No permitido | No permitido |
| CU-04 Consultar información de asignatura | Permitido | Permitido | Permitido |
| CU-05 Buscar y filtrar asignaturas | Permitido | Permitido | Permitido |
| CU-06 Consultar temario de asignatura | Permitido | Permitido | Permitido |
| CU-07 Registrar asignatura | No permitido | No permitido | Permitido |
| CU-08 Modificar asignatura | No permitido | No permitido | Permitido |
| CU-09 Activar o desactivar asignatura | No permitido | No permitido | Permitido |
| CU-10 Definir datos académicos | No permitido | No permitido | Permitido |
| CU-11 Definir seriación | No permitido | No permitido | Permitido |
| CU-12 Gestionar plan de estudios y mapa curricular | No permitido | No permitido | Permitido |
| CU-13 Registrar temario de asignatura | No permitido | No permitido | Permitido |

Los actores deben iniciar sesión. El alumno consulta solo su trayectoria; el Profesor y el Coordinador académico consultan planes autorizados. El Coordinador académico administra únicamente los programas a su cargo. Ningún caso de uso elimina físicamente asignaturas.

# Diagrama de contexto

El diagrama de contexto sitúa a Asignaturas/Materias frente a sus actores y a los módulos con los que intercambia información. Los servicios y el acceso a datos se muestran en los diagramas de componentes.

**Código fuente:** [Diagrama de contexto](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-contexto.wsd)

![Contexto del módulo](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-contexto.png)

# Diagrama de casos de uso

El diagrama de casos de uso muestra qué funciones ofrece el módulo y qué actor puede iniciar cada una. Las restricciones concretas se explican en la matriz de permisos.

**Código fuente:** [Diagrama de casos de uso](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dcu.wsd)

![Diagrama de casos de uso del Módulo 4: Asignaturas/Materias](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dcu.png)




# Diagrama de componentes

El diagrama de componentes muestra los servicios del módulo, el repositorio académico y la base de datos. Distingue la consulta curricular, la administración de asignaturas y la gestión de temarios.

**Código fuente:** [Diagrama de componentes del Módulo 4](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco.wsd)

![Diagrama de componentes - Módulo 4: Asignaturas/Materias](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco.png)

Cada vista individual muestra los componentes que participan en un caso de uso.

## Consultas generales

### CU-01: Consultar mapa curricular

La interfaz y el servicio curricular consultan el plan autorizado y sus asignaturas para presentar el mapa al alumno, Profesor o Coordinador académico.

**Código fuente:** [Diagrama de componentes CU-01](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu01.wsd)

![Diagrama de componentes - CU-01: Consultar mapa curricular](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu01.png)

### CU-04: Consultar información de asignatura

La interfaz solicita al servicio de asignaturas los datos académicos de la unidad seleccionada, incluidos sus datos del plan.

**Código fuente:** [Diagrama de componentes CU-04](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu04.wsd)

![Diagrama de componentes - CU-04: Consultar información de asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu04.png)

### CU-05: Buscar y filtrar asignaturas

La interfaz envía los criterios al servicio de asignaturas, que consulta el repositorio y devuelve las coincidencias disponibles.

**Código fuente:** [Diagrama de componentes CU-05](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu05.wsd)

![Diagrama de componentes - CU-05: Buscar y filtrar asignaturas](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu05.png)

### CU-06: Consultar temario de asignatura

El servicio de temarios obtiene del repositorio el archivo o enlace vigente asociado con la asignatura consultada.

**Código fuente:** [Diagrama de componentes CU-06](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu06.wsd)

![Diagrama de componentes - CU-06: Consultar temario de asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu06.png)

## Consultas del alumno

### CU-02: Consultar avance curricular

El servicio curricular combina el plan del módulo con los datos de Alumnos, Inscripciones y Calificaciones para calcular el avance del alumno.

**Código fuente:** [Diagrama de componentes CU-02](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu02.wsd)

![Diagrama de componentes - CU-02: Consultar avance curricular](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu02.png)

### CU-03: Consultar asignaturas sugeridas

El servicio curricular consulta el plan y la seriación, junto con las inscripciones y acreditaciones oficiales y el siguiente periodo escolar, para preparar sugerencias sin realizar la inscripción.

**Código fuente:** [Diagrama de componentes CU-03](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu03.wsd)

![Diagrama de componentes - CU-03: Consultar asignaturas sugeridas](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu03.png)

## Gestión académica

### CU-07: Registrar asignatura

La interfaz administrativa envía el registro al servicio de asignaturas, que valida la clave y guarda la nueva unidad en el repositorio.

**Código fuente:** [Diagrama de componentes CU-07](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu07.wsd)

![Diagrama de componentes - CU-07: Registrar asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu07.png)

### CU-08: Modificar asignatura

El servicio de asignaturas recupera el registro existente, valida los cambios solicitados y los guarda en el repositorio académico.

**Código fuente:** [Diagrama de componentes CU-08](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu08.wsd)

![Diagrama de componentes - CU-08: Modificar asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu08.png)

### CU-09: Activar o desactivar asignatura

El servicio de asignaturas cambia la disponibilidad de la unidad en el repositorio, conservando sus referencias históricas.

**Código fuente:** [Diagrama de componentes CU-09](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu09.wsd)

![Diagrama de componentes - CU-09: Activar o desactivar asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu09.png)

### CU-10: Definir datos académicos

El servicio curricular valida horas, créditos y clasificaciones del plan antes de guardar los datos académicos de la asignatura.

**Código fuente:** [Diagrama de componentes CU-10](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu10.wsd)

![Diagrama de componentes - CU-10: Definir datos académicos](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu10.png)

### CU-11: Definir seriación

El servicio curricular consulta las asignaturas del plan y valida la relación de antecedente y consecuente antes de guardar la seriación.

**Código fuente:** [Diagrama de componentes CU-11](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu11.wsd)

![Diagrama de componentes - CU-11: Definir seriación](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu11.png)

### CU-12: Gestionar plan de estudios y mapa curricular

El servicio curricular organiza las asignaturas y semestres del plan; el repositorio conserva la estructura que se muestra como mapa curricular.

**Código fuente:** [Diagrama de componentes CU-12](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu12.wsd)

![Diagrama de componentes - CU-12: Gestionar plan de estudios y mapa curricular](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu12.png)

### CU-13: Registrar temario de asignatura

El servicio de temarios valida la referencia institucional y la asocia con la asignatura en el repositorio académico.

**Código fuente:** [Diagrama de componentes CU-13](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu13.wsd)

![Diagrama de componentes - CU-13: Registrar temario de asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu13.png)

# Diagrama de actividades

Representa el flujo de acciones y decisiones de cada funcionalidad. Se muestra un diagrama por cada caso de uso.

Los flujos de los diagramas de actividades parten del **Menú principal** y desde ahí se accede al **Panel de Asignaturas/Materias** antes de seleccionar la funcionalidad correspondiente. Se considera que el actor cuenta con una sesión autenticada; la autenticación pertenece al **Módulo de Inicio de Sesión**.

## Consultas generales

### CU-01: Consultar mapa curricular

El actor autorizado accede al módulo desde el menú principal y consulta la organización de las asignaturas de su plan permitido.

**Código fuente:** [Diagrama de actividades CU-01](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu01.wsd)

![Diagrama de actividades - CU-01: Consultar mapa curricular](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu01.png)

### CU-04: Consultar información de asignatura

El alumno, Profesor o Coordinador académico consulta la información académica de una asignatura de un plan autorizado.

**Código fuente:** [Diagrama de actividades CU-04](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu04.wsd)

![Diagrama de actividades - CU-04: Consultar información de asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu04.png)

### CU-05: Buscar y filtrar asignaturas

El actor autorizado busca asignaturas mediante los criterios disponibles y puede ajustar los filtros para refinar los resultados.

**Código fuente:** [Diagrama de actividades CU-05](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu05.wsd)

![Diagrama de actividades - CU-05: Buscar y filtrar asignaturas](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu05.png)

### CU-06: Consultar temario de asignatura

El alumno, Profesor o Coordinador académico consulta el archivo o enlace institucional del temario asociado a una asignatura.

**Código fuente:** [Diagrama de actividades CU-06](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu06.wsd)

![Diagrama de actividades - CU-06: Consultar temario de asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu06.png)

## Consultas del alumno

### CU-02: Consultar avance curricular

El alumno consulta su avance con el plan que le corresponde. El sistema concilia acreditaciones, inscripciones y resultados no acreditados; suma los créditos acreditados sin duplicar asignaturas.

**Código fuente:** [Diagrama de actividades CU-02](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu02.wsd)

![Diagrama de actividades - CU-02: Consultar avance curricular](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu02.png)

### CU-03: Consultar asignaturas sugeridas

El alumno consulta opciones para el siguiente periodo escolar. El sistema excluye asignaturas acreditadas o inscritas y revisa la seriación y el estado de las incorporaciones del plan. Una sugerencia no realiza la inscripción.

**Código fuente:** [Diagrama de actividades CU-03](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu03.wsd)

![Diagrama de actividades - CU-03: Consultar asignaturas sugeridas](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu03.png)

## Gestión académica

### CU-07: Registrar asignatura

El Coordinador académico registra una nueva asignatura después de validar los datos requeridos y comprobar que su clave no esté duplicada.

**Código fuente:** [Diagrama de actividades CU-07](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu07.wsd)

![Diagrama de actividades - CU-07: Registrar asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu07.png)

### CU-08: Modificar asignatura

El Coordinador académico modifica la información general de una asignatura existente conservando sus relaciones y antecedentes no modificados.

**Código fuente:** [Diagrama de actividades CU-08](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu08.wsd)

![Diagrama de actividades - CU-08: Modificar asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu08.png)

### CU-09: Activar o desactivar asignatura

El Coordinador académico cambia el estado de una asignatura sin eliminar su información histórica.

**Código fuente:** [Diagrama de actividades CU-09](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu09.wsd)

![Diagrama de actividades - CU-09: Activar o desactivar asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu09.png)

### CU-10: Definir datos académicos

El Coordinador académico selecciona el plan y la asignatura incorporada antes de definir su carga y clasificación académica. Si el plan está vigente, los cambios se preparan en una nueva versión.

**Código fuente:** [Diagrama de actividades CU-10](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu10.wsd)

![Diagrama de actividades - CU-10: Definir datos académicos](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu10.png)

### CU-11: Definir seriación

El Coordinador académico establece las relaciones de antecedente o consecuente entre asignaturas y el sistema valida su consistencia.

**Código fuente:** [Diagrama de actividades CU-11](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu11.wsd)

![Diagrama de actividades - CU-11: Definir seriación](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu11.png)

### CU-12: Gestionar plan de estudios y mapa curricular

El Coordinador académico agrega o reorganiza incorporaciones por semestre. Un plan vigente se conserva y los cambios se preparan en otra versión; ninguna incorporación con referencias históricas se elimina.

**Código fuente:** [Diagrama de actividades CU-12](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu12.wsd)

![Diagrama de actividades - CU-12: Gestionar plan de estudios y mapa curricular](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu12.png)

### CU-13: Registrar temario de asignatura

El Coordinador académico registra una nueva versión del temario. El sistema conserva la anterior y actualiza la vigencia de ambas en una sola operación.

**Código fuente:** [Diagrama de actividades CU-13](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu13.wsd)

![Diagrama de actividades - CU-13: Registrar temario de asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu13.png)

# Diagrama de secuencia

Los diagramas de secuencia muestran el orden en que interactúan los actores y componentes para realizar cada caso de uso.

## Consultas generales

### CU-01: Consultar mapa curricular

El actor autorizado abre el mapa; el sistema identifica el plan permitido, consulta sus semestres y asignaturas y devuelve la organización curricular o informa si falta el plan.

**Código fuente:** [Diagrama de secuencia CU-01](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu01.wsd)

![Diagrama de secuencia - CU-01: Consultar mapa curricular](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu01.png)

### CU-04: Consultar información de asignatura

El alumno, Profesor o Coordinador académico selecciona una asignatura. El sistema consulta su información académica y la presenta, o informa que no existe.

**Código fuente:** [Diagrama de secuencia CU-04](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu04.wsd)

![Diagrama de secuencia - CU-04: Consultar información de asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu04.png)

### CU-05: Buscar y filtrar asignaturas

El actor autorizado indica criterios de búsqueda; el sistema consulta las asignaturas y muestra las coincidencias o comunica que no encontró resultados.

**Código fuente:** [Diagrama de secuencia CU-05](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu05.wsd)

![Diagrama de secuencia - CU-05: Buscar y filtrar asignaturas](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu05.png)

### CU-06: Consultar temario de asignatura

El alumno, Profesor o Coordinador académico solicita el temario; el sistema busca la referencia vigente y presenta el recurso o informa que no está disponible.

**Código fuente:** [Diagrama de secuencia CU-06](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu06.wsd)

![Diagrama de secuencia - CU-06: Consultar temario de asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu06.png)

## Consultas del alumno

### CU-02: Consultar avance curricular

El sistema obtiene el plan del alumno y consulta inscripciones y acreditaciones oficiales. Con esos datos calcula el avance y lo presenta; si faltan datos, informa que no puede calcularlo.

**Código fuente:** [Diagrama de secuencia CU-02](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu02.wsd)

![Diagrama de secuencia - CU-02: Consultar avance curricular](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu02.png)

### CU-03: Consultar asignaturas sugeridas

El sistema consulta el plan, las asignaturas inscritas y las acreditadas; revisa la seriación y presenta las opciones elegibles para el siguiente periodo.

**Código fuente:** [Diagrama de secuencia CU-03](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu03.wsd)

![Diagrama de secuencia - CU-03: Consultar asignaturas sugeridas](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu03.png)

## Gestión académica

### CU-07: Registrar asignatura

El Coordinador académico envía los datos de una asignatura. El sistema valida la clave y los campos requeridos, registra la unidad y confirma el resultado.

**Código fuente:** [Diagrama de secuencia CU-07](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu07.wsd)

![Diagrama de secuencia - CU-07: Registrar asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu07.png)

### CU-08: Modificar asignatura

El Coordinador académico selecciona una asignatura y envía los cambios. El sistema comprueba los datos, actualiza el registro y confirma la modificación.

**Código fuente:** [Diagrama de secuencia CU-08](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu08.wsd)

![Diagrama de secuencia - CU-08: Modificar asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu08.png)

### CU-09: Activar o desactivar asignatura

El Coordinador académico solicita activar o desactivar una asignatura; el sistema verifica su estado, guarda el cambio y conserva el historial.

**Código fuente:** [Diagrama de secuencia CU-09](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu09.wsd)

![Diagrama de secuencia - CU-09: Activar o desactivar asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu09.png)

### CU-10: Definir datos académicos

El Coordinador académico envía horas, créditos y clasificaciones. El sistema valida su consistencia con el plan, guarda los datos y confirma la operación.

**Código fuente:** [Diagrama de secuencia CU-10](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu10.wsd)

![Diagrama de secuencia - CU-10: Definir datos académicos](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu10.png)

### CU-11: Definir seriación

El Coordinador académico indica antecedente y consecuente. El sistema comprueba que pertenecen al mismo plan y que no forman un ciclo antes de guardar la relación.

**Código fuente:** [Diagrama de secuencia CU-11](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu11.wsd)

![Diagrama de secuencia - CU-11: Definir seriación](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu11.png)

### CU-12: Gestionar plan de estudios y mapa curricular

El Coordinador académico reorganiza asignaturas por semestre. El sistema conserva los registros históricos y, si el plan ya está vigente, prepara una nueva versión antes de mostrar el mapa actualizado.

**Código fuente:** [Diagrama de secuencia CU-12](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu12.wsd)

![Diagrama de secuencia - CU-12: Gestionar plan de estudios y mapa curricular](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu12.png)

### CU-13: Registrar temario de asignatura

El Coordinador académico proporciona el archivo o enlace institucional. El sistema conserva las versiones anteriores y actualiza la vigencia en una sola operación.

**Código fuente:** [Diagrama de secuencia CU-13](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu13.wsd)

![Diagrama de secuencia - CU-13: Registrar temario de asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu13.png)

# Diagrama de estados

El diagrama muestra el ciclo administrativo de una asignatura: después del registro queda activa, puede desactivarse y reactivarse sin borrar su historial. Definir créditos, seriación o temario son operaciones de configuración; consultar la trayectoria es una función del alumno, no un estado persistente de `Asignatura`.

**Código fuente:** [Diagrama de estados de Asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-des-asignatura.wsd)

![Estados de asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-des-asignatura.png)

# Diagrama de clases

El modelo distingue `Asignatura`, que identifica una materia, de `AsignaturaPlan`, que registra sus datos académicos dentro de un plan. Así, una misma asignatura puede aparecer en varios planes con datos curriculares diferentes. Al registrar la materia se valida su identidad; sus datos académicos se definen al incorporarla a un plan, incluso si ambas acciones se realizan en la misma sesión.

**Código fuente:** [Diagrama de clases del módulo](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dcl.wsd)

![Clases del módulo de Asignaturas/Materias](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dcl.png)

## Clases del módulo

Las clases principales guardan la identidad de las asignaturas, su ubicación en los planes y las relaciones necesarias para consultarlas.

| Clase | Descripción |
|---|---|
| `ProgramaEducativo` | Programa académico al que pertenece un plan. |
| `PlanEstudios` | Versión curricular con créditos requeridos y número de semestres. |
| `Asignatura` | Unidad de aprendizaje identificada por su clave y nombre oficiales. |
| `AsignaturaPlan` | Datos de una asignatura dentro de un plan: semestre, horas, créditos y clasificación. |
| `Seriacion` | Relación de antecedente y consecuente entre incorporaciones del mismo plan. |
| `Temario` | Archivo o enlace institucional de una asignatura, con su vigencia. |
| `EspacioAcademico` | Dependencia institucional donde puede impartirse una asignatura. |

`AreaCurricular`, `TipoUnidadAprendizaje`, `NucleoFormacion` y la relación `AsignaturaEspacio` se detallan en el [diagrama complementario de catálogos](#catálogos). `semestre` es un atributo `INT` de `AsignaturaPlan`; no necesita una entidad propia.

## Relaciones entre clases

Las líneas muestran cuántos registros pueden relacionarse. En UML, `1` significa exactamente uno y `0..*` significa ninguno o varios. El rombo negro señala composición: una incorporación curricular no existe sin su plan.

| Relación | Multiplicidad UML | Explicación |
|---|---|---|
| `ProgramaEducativo` — `PlanEstudios` | `1` a `0..*` | Un programa puede conservar varios planes; cada plan pertenece a un programa. |
| `PlanEstudios` — `AsignaturaPlan` | `1` a `0..*` | Un plan contiene incorporaciones de asignaturas; cada incorporación pertenece a un solo plan. |
| `Asignatura` — `AsignaturaPlan` | `1` a `0..*` | Una asignatura puede figurar en varios planes; cada incorporación corresponde a una sola asignatura. |
| `AsignaturaPlan` — `Seriacion` | `1` a `0..*` por extremo | Una incorporación puede ser antecedente o consecuente de varias relaciones del mismo plan. |
| `Asignatura` — `Temario` | `1` a `0..*` | Puede conservar varias versiones de temario, con una sola vigente cuando haya una versión publicada. |
| `Asignatura` — `EspacioAcademico` | `0..*` a `0..*` mediante `AsignaturaEspacio` | La relación `AsignaturaEspacio` permite varios espacios para una asignatura; no identifica aula ni grupo. |

## Operaciones del modelo

Cada operación se invoca sobre un objeto ya identificado. La autorización del actor se valida antes de ejecutarla.

| Clase y operación | Acción y resultado |
|---|---|
| `PlanEstudios.obtenerMapaCurricular()` | Ordena las incorporaciones y devuelve la vista del mapa. |
| `Asignatura.activar()` / `desactivar()` | Cambia la disponibilidad y confirma el nuevo estado sin borrar el registro. |
| `AsignaturaPlan.obtenerPrerrequisitos()` | Devuelve los antecedentes de esa incorporación. |
| `Seriacion.validarAciclica()` | Indica si la relación mantiene la seriación libre de ciclos. |

## Ejemplo: Ingeniería de software I

El [programa oficial de Ingeniería de software I](https://fi.uaemex.mx/portal/docs/coordinaciones/ICO/planF19/Periodo_5/INGENIERIA_DE_SOFTWARE_I.pdf) registra los siguientes datos para Ingeniería en Computación, plan 2019.

**Asignatura**

| Dato | Valor oficial |
|---|---|
| Clave | LINC26 |
| Nombre | Ingeniería de software I |

**AsignaturaPlan**

| Dato | Valor oficial |
|---|---|
| Plan de estudios | Ingeniería en Computación, 2019 (ICO-F19) |
| Semestre | 5 |
| Horas teóricas | 3 |
| Horas prácticas | 1 |
| Total de horas | 4, calculado |
| Créditos | 7 |
| Carácter | Obligatoria |
| Tipo | Curso |
| Área curricular | Ciencias de la Ingeniería |
| Núcleo de formación | Sustantivo |

La clave y el nombre identifican la asignatura; el semestre, las horas, los créditos y las clasificaciones describen su participación en este plan. Si una materia se comparte entre programas como formación común, conserva su identidad en `Asignatura` y tiene una incorporación `AsignaturaPlan` por cada plan. El ejemplo no limita el módulo a ICO-F19.

# Diccionario de datos

El diccionario describe los campos persistentes del **modelo lógico propuesto**; no afirma que ya exista una base de datos implementada. **PK**: clave primaria; **FK**: clave foránea; **NOT NULL**: dato obligatorio; **UNIQUE**: valor o combinación sin duplicados; **CHECK**: regla de validación. **N/A** en valor por defecto significa que no se define uno; `NULL` indica que el campo puede quedar sin valor.

## ProgramaEducativo

- **Entidad:** ProgramaEducativo.
- **Descripción:** Identifica el programa académico al que pertenecen los planes de estudio.

| Nombre del campo | Tipo de dato | Longitud | Restricciones | Valor por defecto | Descripción y regla de negocio |
|---|---|---|---|---|---|
| idPrograma | INT | N/A | PK, NOT NULL | Autoincremental | Identificador interno del programa. |
| clave | VARCHAR | 20 | UNIQUE, NOT NULL | N/A | Clave institucional; conserva letras y ceros iniciales. |
| nombre | VARCHAR | 160 | NOT NULL | N/A | Nombre oficial del programa. |

## PlanEstudios

- **Entidad:** PlanEstudios.
- **Descripción:** Guarda una versión de la estructura curricular de un programa educativo.

| Nombre del campo | Tipo de dato | Longitud | Restricciones | Valor por defecto | Descripción y regla de negocio |
|---|---|---|---|---|---|
| idPlan | INT | N/A | PK, NOT NULL | Autoincremental | Identificador interno del plan. |
| idPrograma | INT | N/A | FK ProgramaEducativo, NOT NULL | N/A | Programa al que pertenece el plan. |
| clave | VARCHAR | 30 | NOT NULL, UNIQUE (idPrograma, clave) | N/A | Clave o versión institucional del plan. |
| numeroSemestres | INT | N/A | NOT NULL, CHECK (> 0) | N/A | Cantidad de semestres definida por este plan; no se fija un máximo global. |
| creditosRequeridos | INT | N/A | NOT NULL, CHECK (> 0) | N/A | Créditos exigidos para completar este plan. |
| estado | ENUM | N/A | NOT NULL, CHECK (Borrador, Vigente, Cerrado) | Borrador | Estado administrativo propuesto; vigente exige aprobación del plan. |

## Asignatura

- **Entidad:** Asignatura.
- **Descripción:** Contiene la identidad de una unidad de aprendizaje del catálogo institucional.

| Nombre del campo | Tipo de dato | Longitud | Restricciones | Valor por defecto | Descripción y regla de negocio |
|---|---|---|---|---|---|
| idAsignatura | INT | N/A | PK, NOT NULL | Autoincremental | Identificador interno; el tipo compartido con Calendario requiere acuerdo. |
| clave | VARCHAR | 30 | UNIQUE, NOT NULL | N/A | Clave institucional; no debe repetirse ni convertirse a número. |
| nombre | VARCHAR | 160 | NOT NULL | N/A | Nombre oficial de la asignatura. |
| estado | ENUM | N/A | NOT NULL, CHECK (Activa, Inactiva) | Activa | Disponibilidad en el catálogo; desactivar no borra el historial. |

## AsignaturaPlan

- **Entidad:** AsignaturaPlan.
- **Descripción:** Relaciona una asignatura con un plan y sus datos académicos en ese plan.

| Nombre del campo | Tipo de dato | Longitud | Restricciones | Valor por defecto | Descripción y regla de negocio |
|---|---|---|---|---|---|
| idAsignaturaPlan | INT | N/A | PK, NOT NULL | Autoincremental | Identificador de la incorporación. |
| idPlan | INT | N/A | FK PlanEstudios, NOT NULL | N/A | Plan al que pertenece. |
| idAsignatura | INT | N/A | FK Asignatura, NOT NULL, UNIQUE (idPlan, idAsignatura) | N/A | Una asignatura se incorpora una sola vez en cada versión del plan. |
| semestre | INT | N/A | CHECK (> 0 y <= numeroSemestres del plan); admite NULL cuando el plan permite ubicación flexible | NULL | Posición curricular, como 5; no es un periodo escolar con fechas. |
| horasTeoricas | INT | N/A | NOT NULL, CHECK (>= 0) | 0 | Horas teóricas semanales; el cero indica ausencia de horas teóricas. |
| horasPracticas | INT | N/A | NOT NULL, CHECK (>= 0) | 0 | Horas prácticas semanales; el cero indica ausencia de horas prácticas. |
| creditos | INT | N/A | NOT NULL, CHECK (>= 0) | N/A | Créditos del plan aprobado; no se infieren solo de las horas. |
| caracter | ENUM | N/A | NOT NULL, CHECK (Obligatoria, Optativa) | N/A | Carácter de la unidad dentro de este plan. |
| idTipo | INT | N/A | FK TipoUnidadAprendizaje, NOT NULL | N/A | Tipo académico comprobado en el programa oficial. |
| idArea | INT | N/A | FK AreaCurricular, NOT NULL | N/A | Área curricular válida para el mismo plan. |
| idNucleo | INT | N/A | FK NucleoFormacion, NOT NULL | N/A | Núcleo de formación aplicable. |

`totalHoras` es un atributo derivado (`horasTeoricas + horasPracticas`) y no se almacena. El semestre puede quedar sin valor solo si el plan admite optativas u otras unidades sin ubicación fija.

## Seriacion

- **Entidad:** Seriacion.
- **Descripción:** Vincula dos incorporaciones del mismo plan: antecedente y consecuente.

| Nombre del campo | Tipo de dato | Longitud | Restricciones | Valor por defecto | Descripción y regla de negocio |
|---|---|---|---|---|---|
| idSeriacion | INT | N/A | PK, NOT NULL | Autoincremental | Identificador de la relación. |
| idAntecedente | INT | N/A | FK AsignaturaPlan, NOT NULL | N/A | Incorporación que debe acreditarse antes. |
| idConsecuente | INT | N/A | FK AsignaturaPlan, NOT NULL, UNIQUE (idAntecedente, idConsecuente), CHECK (distintos) | N/A | Incorporación dependiente; ambas deben pertenecer al mismo plan y no formar ciclos. |

## Temario

- **Entidad:** Temario.
- **Descripción:** Guarda una versión del archivo o enlace institucional de una asignatura.

| Nombre del campo | Tipo de dato | Longitud | Restricciones | Valor por defecto | Descripción y regla de negocio |
|---|---|---|---|---|---|
| idTemario | INT | N/A | PK, NOT NULL | Autoincremental | Identificador de la versión. |
| idAsignatura | INT | N/A | FK Asignatura, NOT NULL | N/A | Asignatura documentada. |
| tipoRecurso | ENUM | N/A | NOT NULL, CHECK (Archivo, Enlace) | N/A | Forma de acceso al programa de estudios. |
| referencia | VARCHAR | 2048 | NOT NULL | N/A | Ruta o URL institucional; debe ser accesible y permitida. |
| vigente | BOOLEAN | N/A | NOT NULL | FALSE | Solo una versión por asignatura puede estar vigente; el cambio de versión es atómico. |

## EspacioAcademico

- **Entidad:** EspacioAcademico.
- **Descripción:** Identifica una dependencia institucional donde puede impartirse una asignatura.

| Nombre del campo | Tipo de dato | Longitud | Restricciones | Valor por defecto | Descripción y regla de negocio |
|---|---|---|---|---|---|
| idEspacio | INT | N/A | PK, NOT NULL | Autoincremental | Identificador interno; no se presenta como clave oficial. |
| nombre | VARCHAR | 160 | UNIQUE, NOT NULL | N/A | Denominación institucional del espacio. |

## AsignaturaEspacio

- **Entidad:** AsignaturaEspacio.
- **Descripción:** Relaciona una asignatura con un espacio académico.

| Nombre del campo | Tipo de dato | Longitud | Restricciones | Valor por defecto | Descripción y regla de negocio |
|---|---|---|---|---|---|
| idAsignatura | INT | N/A | PK compuesta, FK Asignatura, NOT NULL | N/A | Asignatura disponible en el espacio. |
| idEspacio | INT | N/A | PK compuesta, FK EspacioAcademico, NOT NULL | N/A | Espacio asociado. |

## AreaCurricular

- **Entidad:** AreaCurricular.
- **Descripción:** Contiene las áreas válidas dentro de un plan de estudios.

| Nombre del campo | Tipo de dato | Longitud | Restricciones | Valor por defecto | Descripción y regla de negocio |
|---|---|---|---|---|---|
| idArea | INT | N/A | PK, NOT NULL | Autoincremental | Identificador interno del área. |
| idPlan | INT | N/A | FK PlanEstudios, NOT NULL | N/A | Plan que define el área. |
| nombre | VARCHAR | 160 | NOT NULL, UNIQUE (idPlan, nombre) | N/A | Denominación oficial dentro del plan. |

## TipoUnidadAprendizaje

- **Entidad:** TipoUnidadAprendizaje.
- **Descripción:** Registra tipos académicos respaldados por programas oficiales.

| Nombre del campo | Tipo de dato | Longitud | Restricciones | Valor por defecto | Descripción y regla de negocio |
|---|---|---|---|---|---|
| idTipo | INT | N/A | PK, NOT NULL | Autoincremental | Identificador interno del tipo. |
| nombre | VARCHAR | 80 | UNIQUE, NOT NULL | N/A | Nombre institucional del tipo; no se captura como texto libre en AsignaturaPlan. |

## NucleoFormacion

- **Entidad:** NucleoFormacion.
- **Descripción:** Contiene los núcleos de formación aplicables a los planes.

| Nombre del campo | Tipo de dato | Longitud | Restricciones | Valor por defecto | Descripción y regla de negocio |
|---|---|---|---|---|---|
| idNucleo | INT | N/A | PK, NOT NULL | Autoincremental | Identificador interno del núcleo. |
| nombre | VARCHAR | 80 | UNIQUE, NOT NULL | N/A | Nombre institucional del núcleo. |

El avance curricular es **créditos de incorporaciones acreditadas ÷ créditos requeridos del plan × 100**. Cada asignatura del plan se cuenta una sola vez, aunque tenga varios intentos. Las acreditaciones provienen de Calificaciones y las inscripciones de Inscripciones; el porcentaje no se guarda en este módulo.

# Catálogos

Los valores institucionales se consultaron en el [mapa curricular ICO-F19](https://fi.uaemex.mx/portal/docs/coordinaciones/ICO/planF3/Mapa_Curricular_ICO_F19.pdf), programas oficiales de asignaturas y fuentes de la UAEMéx. Cada plan define los valores que le corresponden; los dominios cerrados propuestos por el sistema se indican por separado.

## Carácter de la asignatura

El carácter indica si una asignatura debe acreditarse obligatoriamente o puede elegirse entre las opciones del plan. Se define en `AsignaturaPlan` porque puede variar entre planes. Sus valores son:

| Valor | Descripción |
|---|---|
| Obligatoria | Debe acreditarse para completar el plan. |
| Optativa | Puede elegirse entre las opciones establecidas por el plan. |

## Tipo de unidad de aprendizaje

El tipo indica la forma académica en que se desarrolla una asignatura. `AsignaturaPlan.idTipo` referencia `TipoUnidadAprendizaje`; sus valores se toman del programa oficial correspondiente. Ejemplos verificados:

| Tipo de unidad de aprendizaje | Asignatura |
|---|---|
| Curso | [Ingeniería de software I](https://fi.uaemex.mx/portal/docs/coordinaciones/ICO/planF19/Periodo_5/INGENIERIA_DE_SOFTWARE_I.pdf) |
| Taller | [Inglés 5](https://fi.uaemex.mx/portal/docs/coordinaciones/ICO/planF19/Periodo_2/Ingles_5.pdf) |
| Curso-Laboratorio | [Programación orientada a objetos, plan 2013](https://fi.uaemex.mx/portal/docs/coordinaciones/ICO/planF2/Programacion_e_ingenieria_de_software/Programacion_Orientado_a_Objetos_2013.pdf) |

Son ejemplos de programas y planes distintos, no una lista exhaustiva de tipos. La modalidad del programa educativo no equivale al tipo de unidad.

## Núcleo de formación

El núcleo agrupa las unidades según su función en el plan. `AsignaturaPlan.idNucleo` referencia `NucleoFormacion` y permite consultar el avance por núcleo. En ICO-F19 se utilizan los tres valores siguientes:

| Valor | Descripción |
|---|---|
| Básico | Fundamentos de la formación. |
| Sustantivo | Formación disciplinaria. |
| Integral | Integración y aplicación profesional. |

## Área curricular

El área curricular permite clasificar las asignaturas según su campo de conocimiento. Se define en `AsignaturaPlan`, ya que puede variar según el programa educativo. Ejemplos verificados en ICO-F19:

| Área curricular | Asignatura |
|---|---|
| Ciencias Básicas | [Álgebra superior](https://fi.uaemex.mx/portal/docs/coordinaciones/ICO/planF19/Periodo_1/AlgebraSuperior.pdf) |
| Ciencias Sociales y Humanidades | [Inglés 5](https://fi.uaemex.mx/portal/docs/coordinaciones/ICO/planF19/Periodo_2/Ingles_5.pdf) |
| Ciencias de la Ingeniería | [Ingeniería de software I](https://fi.uaemex.mx/portal/docs/coordinaciones/ICO/planF19/Periodo_5/INGENIERIA_DE_SOFTWARE_I.pdf) |
| Ingeniería Aplicada y Diseño de Ingeniería | [Robótica](https://fi.uaemex.mx/portal/docs/coordinaciones/ICO/planF19/Periodo_7/PERobotica_ICO.pdf) |

Los ejemplos no representan todas las áreas de los demás programas educativos.



## Estado de la asignatura

`Asignatura.estado` indica la disponibilidad administrativa de la unidad. Este dominio cerrado es **propuesto por el sistema**:

| Valor | Descripción |
|---|---|
| Activa | Disponible para las operaciones autorizadas. |
| Inactiva | Conservada para consulta histórica, sin nuevas incorporaciones. |

## Estado del plan de estudios

`PlanEstudios.estado` distingue versiones en preparación, aplicables e históricas. Este dominio cerrado es **propuesto por el sistema** y requiere acuerdo institucional:

| Valor | Descripción |
|---|---|
| Borrador | Versión en preparación; no se usa para trayectorias oficiales. |
| Vigente | Versión aprobada y aplicable a la cohorte correspondiente. |
| Cerrado | Versión conservada históricamente, sin nuevas incorporaciones. |

## Tipo de recurso del temario

`Temario.tipoRecurso` indica cómo se consulta el programa de estudios. Este dominio cerrado es **propuesto por el sistema**:

| Valor | Descripción |
|---|---|
| Archivo | Documento institucional almacenado y consultable. |
| Enlace | Dirección de un recurso institucional. |

## Espacio académico

`EspacioAcademico` identifica la dependencia donde una asignatura puede impartirse, y `AsignaturaEspacio` vincula la asignatura con ella. La [UAEMéx registró en su Programa anual 2026](https://sdfi.uaemex.mx/docs/InfBasCon/Evaluaciones/MIR/2026/PA_NS_2026_Doc_Redefinicion.pdf) **41 espacios en los que se imparten estudios profesionales**: una escuela, 21 facultades, 12 centros universitarios y siete unidades académicas profesionales. No se trata de aulas ni grupos. Ejemplos:

| Espacio académico | Tipo |
|---|---|
| Facultad de Ingeniería | Facultad |
| Centro Universitario UAEM Atlacomulco | Centro universitario |
| Unidad Académica Profesional Tianguistenco | Unidad académica profesional |

La tabla muestra ejemplos y no el padrón completo. El [mapa ICO-F19](https://fi.uaemex.mx/portal/docs/coordinaciones/ICO/planF3/Mapa_Curricular_ICO_F19.pdf) y el [programa de Sistemas digitales](https://fi.uaemex.mx/portal/docs/coordinaciones/ICO/planF19/Periodo_7/PESistemas_digitales.pdf) respaldan esas denominaciones; cada asignatura se asocia solo con los espacios que correspondan.

## Estado de la asignatura para el alumno

La trayectoria usa información de Inscripciones y Calificaciones. Estos estados sirven para interpretar el avance del alumno y no son estados de `Asignatura` ni se guardan en el catálogo del módulo.

| Valor | Significado |
|---|---|
| Pendiente | No tiene inscripción vigente ni resultado oficial registrado. |
| Inscrita | Tiene una inscripción vigente. |
| Acreditada | Cuenta con acreditación oficial. |
| No acreditada | Tiene un resultado oficial sin acreditación. |

Si existe una acreditación oficial, la asignatura se muestra acreditada. Si no la hay y el alumno se reinscribió, se muestra inscrita aunque tenga una reprobación anterior. En otro caso, se muestra no acreditada si existe un resultado oficial sin acreditación, o pendiente si aún no hay resultado ni inscripción. Cada asignatura del plan cuenta una sola vez.

**Código fuente:** [Modelo de catálogos](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-catalogos.wsd)

![Catálogos del módulo](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-catalogos.png)





# Glosario y abreviaturas

| Término | Definición |
|---|---|
| **Asignatura / Materia / U.A.** | Unidad de aprendizaje que forma parte del plan de estudios de un programa educativo. |
| **Programa educativo** | Carrera o programa académico al que pertenece un plan de estudios. |
| **Plan de estudios** | Estructura académica que define y organiza las unidades de aprendizaje de un programa educativo. |
| **Mapa curricular** | Representación de las asignaturas de un plan de estudios y su organización por semestres curriculares. |
| **Seriación** | Relación académica que establece una secuencia entre determinadas unidades de aprendizaje. |
| **Carga académica** | Conjunto de horas y créditos asociados a una unidad de aprendizaje. |
| **Carácter** | Clasificación de una asignatura, por ejemplo obligatoria u optativa. |
| **Tipo** | Forma académica de una unidad de aprendizaje, por ejemplo curso, taller o curso-laboratorio. |
| **Área curricular** | Área académica o disciplinaria a la que pertenece una asignatura. |
| **Núcleo de formación** | Clasificación de una unidad de aprendizaje dentro de los núcleos básico, sustantivo o integral. |
| **Semestre** | Posición numérica de una asignatura dentro de un plan de estudios, por ejemplo 5; no indica fechas de impartición. |
| **Periodo escolar** | Ciclo académico con fechas, gestionado fuera de este módulo, en el que pueden ofertarse e inscribirse asignaturas. |
| **Temario / Programa de estudios** | Documento institucional que contiene la identificación, objetivos, contenidos y organización de una unidad de aprendizaje. |
| **Avance curricular** | Porcentaje de créditos acreditados respecto a los créditos requeridos por el plan. |
| **Asignatura sugerida** | Materia que puede recomendarse al alumno para un periodo posterior de acuerdo con su situación académica y el plan de estudios. |
| **Espacio académico** | Dependencia institucional en la que puede impartirse una asignatura; no equivale a un aula. |
| **Grupo** | Oferta de una asignatura para alumnos y profesores en un periodo escolar; se gestiona fuera de este módulo. |
| **Incorporación curricular / AsignaturaPlan** | Vínculo de una asignatura con un plan que define sus datos académicos y semestre. |
| **Acreditación** | Resultado oficial que confirma que el alumno cumplió una asignatura. |
| **Vigencia** | Condición de la versión de temario que se consulta actualmente; las versiones anteriores se conservan. |
| **RF** | Requerimiento funcional. |
| **RNF** | Requerimiento no funcional. |
| **CU** | Caso de uso. |
| **UML** | Lenguaje Unificado de Modelado (*Unified Modeling Language*). |

# Requerimientos no funcionales

| ID | Categoría | Requerimiento |
|---|---|---|
| **RNF-01** | Usabilidad | La información de las asignaturas y del mapa curricular deberá presentarse de forma clara y comprensible para los usuarios. |
| **RNF-02** | Rendimiento | Las consultas, búsquedas y filtros de asignaturas deberán responder en un tiempo adecuado bajo condiciones normales de uso. |
| **RNF-03** | Seguridad | El sistema deberá restringir las funciones de modificación del catálogo y del plan de estudios a usuarios autorizados. |
| **RNF-04** | Integridad | El sistema deberá conservar la consistencia de la información académica al modificar asignaturas, seriaciones o el plan de estudios. |
| **RNF-05** | Disponibilidad | La información de las asignaturas deberá estar disponible para consulta durante los periodos en que los usuarios requieran acceder al sistema. |
| **RNF-06** | Mantenibilidad | La estructura del módulo deberá permitir actualizar asignaturas, planes de estudio y temarios sin afectar innecesariamente otros módulos. |
