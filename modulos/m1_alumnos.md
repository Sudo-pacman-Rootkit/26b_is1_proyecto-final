# Módulo 1: Alumnos

> **Equipo autor:** Equipo 1 — Alumnos  
> **Nivel arquitectónico:** Nivel 1 (Detalle de Módulo)  
> **Estado:** Actualizado e integrado a `develop`

---

## Resumen

El **Módulo de Alumnos** funciona como el catálogo maestro estudiantil del **Sistema Integral de Control Escolar**. Aquí se administra el expediente institucional de cada estudiante desde su alta hasta su egreso, además de ofrecerle su espacio de autogestión para revisar su información, consultar su Kárdex y descargar constancias en PDF.

> [!NOTE]
> El módulo separa lo que hace **Control Escolar** (registrar alumnos, generar matrícula, modificar datos académicos y aplicar cambios de estatus o bajas lógicas) de lo que hace el **Alumno** por su cuenta (ver su perfil, actualizar contacto y domicilio, consultar su Kárdex y descargar constancias oficiales).

---

## Objetivo y Alcance

### Objetivo general

Mantener centralizado y confiable el padrón estudiantil y los expedientes académicos de la institución, dando a Control Escolar las herramientas para administrar el ciclo del alumno y a los estudiantes un punto único para consultar su avance y tramitar constancias.

### Objetivos específicos

- Registrar alumnos de nuevo ingreso y asignarles una matrícula institucional única.
- Consultar y actualizar los datos académicos y el estatus escolar (`Activo`, `Baja temporal`, `Baja definitiva` o `Egresado`).
- Permitir al alumno ver su perfil y actualizar su teléfono, correo alterno y domicilio.
- Consolidar el historial académico (**Kárdex**) con calificaciones oficializadas para calcular promedio general, créditos acumulados y porcentaje de avance.
- Emitir y descargar constancias de estudios en PDF con folio único cuando el alumno esté activo y tenga inscripción vigente.

### Delimitación del alcance

| Dentro del alcance (Módulo Alumnos) | Fuera del alcance (Delegado a otros módulos) |
| :--- | :--- |
| Alta de alumnos de nuevo ingreso y generación de matrícula única (`UC1`). | Login, cierre de sesión por inactividad y cambio de contraseña *(Módulo de Inicio de Sesión)*. |
| Consulta de expedientes y edición de datos académicos por Control Escolar (`UC2`, `UC3`). | Selección de grupos, reinscripción y horario vigente *(Módulo 2: Inscripciones)*. |
| Cambio de estatus y baja lógica conservando el historial en bitácora (`UC4`). | Definición del mapa curricular y seriación *(Módulo 4: Asignaturas)*. |
| Consulta de perfil y actualización de contacto/domicilio por el alumno (`UC5`, `UC6`). | Captura de asistencias y calificaciones por grupo *(Módulo 8: Registro de Calificaciones)*. |
| Consulta de Kárdex y descarga de constancia en PDF (`UC7`, `UC8`). | Apertura de periodos escolares y ventanas de tiempo *(Módulo 2: Periodo)*. |

---

## Requerimientos Funcionales

- **RF-01 (Registrar alumno y generar matrícula):** Control Escolar puede dar de alta a un alumno de nuevo ingreso con sus datos personales y académicos, validando campos obligatorios y que la CURP no esté duplicada, para asignarle una matrícula institucional única con estatus `Activo`.
- **RF-02 (Consultar alumnos):** Control Escolar puede buscar y ver el listado o detalle de alumnos filtrando por matrícula, nombre o carrera.
- **RF-03 (Modificar datos académicos):** Control Escolar puede actualizar carrera, plan de estudios o semestre del alumno, previa validación de consistencia de los datos y del plan de estudios.
- **RF-04 (Cambiar estatus / Dar de baja alumno):** Control Escolar puede cambiar el estatus del alumno (`Activo`, `Baja temporal`, `Baja definitiva` o `Egresado`) indicando un motivo, validando si la transición está permitida y asentando el movimiento en bitácora sin borrar el historial.
- **RF-05 (Consultar datos personales y académicos):** El alumno puede consultar su información institucional (matrícula, nombre, apellidos, CURP, carrera, plan de estudios, semestre y estatus) junto con sus datos de contacto.
- **RF-06 (Editar datos de contacto y domicilio):** El alumno puede modificar únicamente su teléfono, correo electrónico alterno y domicilio, validando el formato antes de guardar y manteniendo bloqueados sus datos institucionales.
- **RF-07 (Consultar historial académico):** El alumno puede ver su Kárdex ordenado por periodo con materias cursadas, calificaciones oficializadas, créditos acumulados, porcentaje de avance y promedio general.
- **RF-08 (Descargar constancia de estudios):** El sistema genera y permite descargar una constancia oficial en PDF con folio único, verificando estatus `Activo`, periodo escolar activo e inscripción vigente.

### Trazabilidad Requerimientos vs. Casos de Uso

| ID | Requerimiento Funcional | Caso de Uso Asociado | Actor Principal |
| :---: | :--- | :--- | :--- |
| **RF-01** | Alta de expediente y matrícula única | `UC1`: Registrar alumno y generar matrícula | Control Escolar / Administrador |
| **RF-02** | Búsqueda y consulta de padrón | `UC2`: Consultar alumnos | Control Escolar / Administrador |
| **RF-03** | Edición de datos institucionales | `UC3`: Modificar datos académicos del alumno | Control Escolar / Administrador |
| **RF-04** | Baja lógica y control de trayectoria | `UC4`: Cambiar estatus / Dar de baja alumno | Control Escolar / Administrador |
| **RF-05** | Visualización de expediente propio | `UC5`: Consultar datos personales y académicos | Alumno |
| **RF-06** | Actualización de contacto | `UC6`: Editar datos de contacto y domicilio | Alumno |
| **RF-07** | Consulta de Kárdex consolidado | `UC7`: Consultar historial académico (Kárdex) | Alumno |
| **RF-08** | Emisión de documento oficial | `UC8`: Descargar constancia de estudios (PDF) | Alumno |

---

## Actores

| Actor | ¿Qué representa? | Funciones dentro del módulo |
| :--- | :--- | :--- |
| **Control Escolar / Administrador** | Personal administrativo autorizado para gestionar el padrón y el estatus académico de los estudiantes. | Registrar alumnos de nuevo ingreso y generar matrícula, buscar y consultar expedientes, editar datos académicos y aplicar cambios de estatus o bajas lógicas con motivo. |
| **Alumno** | Estudiante registrado en la institución con matrícula asignada y sesión iniciada. | Ver su perfil, actualizar teléfono, correo alterno y domicilio, revisar su Kárdex y solicitar/descargar su constancia de estudios en PDF. |

---

## Diagrama de Casos de Uso

Muestra la frontera del **Módulo de Alumnos** dividida entre las acciones administrativas de Control Escolar (`UC1`–`UC4`) y las de autogestión del alumno (`UC5`–`UC8`).

![Diagrama de casos de uso - Módulo Alumnos](./resources/imgs/n1-m1-alumnos-dcu.png)
Diagrama de casos de uso - Módulo Alumnos(./resourcer/img/n1-m1-alumnos-dcu.wsb)

### Contrato de Precondiciones y Postcondiciones

| Caso de Uso | Precondición | Postcondición |
| :--- | :--- | :--- |
| **UC1: Registrar alumno y generar matrícula** | Control Escolar inició sesión y cuenta con permisos administrativos. | El alumno queda registrado con matrícula única y estatus `Activo`. |
| **UC2: Consultar alumnos** | Control Escolar inició sesión en el sistema. | Se muestra la tabla o el detalle del expediente sin modificar información. |
| **UC3: Modificar datos académicos** | El alumno existe en el padrón y Control Escolar inició sesión. | Se actualizan carrera, plan de estudios o semestre tras validar los datos y el plan. |
| **UC4: Cambiar estatus / Dar de baja** | El alumno existe en el padrón y Control Escolar inició sesión. | Se actualiza el estatus y se guarda el movimiento en bitácora con motivo, sin borrar historial. |
| **UC5: Consultar datos personales** | El alumno inició sesión en el sistema. | Se muestran los datos institucionales (solo lectura) y los datos de contacto. |
| **UC6: Editar datos de contacto** | El alumno inició sesión y captura datos con formato válido. | Se actualizan teléfono, correo alterno y domicilio en la base de datos. |
| **UC7: Consultar historial académico** | El alumno inició sesión en el sistema. | Se muestra el Kárdex por periodo con promedio, créditos y avance (o aviso si aún no hay historial oficial). |
| **UC8: Descargar constancia de estudios** | El alumno inició sesión, está `Activo`, hay periodo activo y cuenta con inscripción vigente. | Se genera el PDF con folio único, se registra la emisión y se descarga el archivo. |

---

## Diagrama de Componentes

Detalla las piezas internas del módulo (`Interfaz Web`, `Controlador de Alumnos`, `Controlador de Documentos`, `Generador de Matrícula`, `Generador de PDF` y `Base de Datos`) y su interacción con módulos externos en cada caso de uso.

### UC1: Registrar alumno y generar matrícula
![Componentes UC1 - Registrar alumno y generar matrícula](./resources/imgs/n1-m1-alumnos-dco-cu01.png)
Componentes UC1 - Registrar alumno y generar matrícula(./resourcer/img/n1-m1-alumnos-dco-cu01.wsb)

### UC2: Consultar alumnos
![Componentes UC2 - Consultar alumnos](./resources/imgs/n1-m1-alumnos-dco-cu02.png)
Componentes UC2 - Consultar alumnos(./resourcer/img/n1-m1-alumnos-dco-cu02.wsb)

### UC3: Modificar datos académicos del alumno
![Componentes UC3 - Modificar datos académicos del alumno](./resources/imgs/n1-m1-alumnos-dco-cu03.png)
Componentes UC3 - Modificar datos académicos del alumno(./resourcer/img/n1-m1-alumnos-dco-cu03.wsb)

### UC4: Cambiar estatus / Dar de baja alumno
![Componentes UC4 - Cambiar estatus / Dar de baja alumno](./resources/imgs/n1-m1-alumnos-dco-cu04.png)
Componentes UC4 - Cambiar estatus / Dar de baja alumno(./resourcer/img/n1-m1-alumnos-dco-cu04.wsb)

### UC5: Consultar datos personales y académicos
![Componentes UC5 - Consultar datos personales y académicos](./resources/imgs/n1-m1-alumnos-dco-cu05.png)
Componentes UC5 - Consultar datos personales y académicos(./resourcer/img/n1-m1-alumnos-dco-cu05.wsb)

### UC6: Editar datos de contacto y domicilio
![Componentes UC6 - Editar datos de contacto y domicilio](./resources/imgs/n1-m1-alumnos-dco-cu06.png)
Componentes UC6 - Editar datos de contacto y domicilio(./resourcer/img/n1-m1-alumnos-dco-cu06.wsb)

### UC7: Consultar historial académico (Kárdex)
![Componentes UC7 - Consultar historial académico (Kárdex)](./resources/imgs/n1-m1-alumnos-dco-cu07.png)
Componentes UC7 - Consultar historial académico (Kárdex)(./resourcer/img/n1-m1-alumnos-dco-cu07.wsb)

### UC8: Descargar constancia de estudios (PDF)
![Componentes UC8 - Descargar constancia de estudios (PDF)](./resources/imgs/n1-m1-alumnos-dco-cu08.png)
Componentes UC8 - Descargar constancia de estudios (PDF)(./resourcer/img/n1-m1-alumnos-dco-cu08.wsb)

---

## Diagrama de Secuencia

Refleja el orden de mensajes entre actores, interfaz web, controladores, módulos externos y base de datos, incluyendo las bifurcaciones (`alt`) para casos válidos o de error/restricción.

### UC1: Registrar alumno y generar matrícula
![Secuencia UC1 - Registrar alumno y generar matrícula](./resources/imgs/n1-m1-alumnos-dse-cu01.png)
Secuencia UC1 - Registrar alumno y generar matrícula(./resourcer/img/n1-m1-alumnos-dse-cu01.wsb)

### UC2: Consultar alumnos
![Secuencia UC2 - Consultar alumnos](./resources/imgs/n1-m1-alumnos-dse-cu02.png)
Secuencia UC2 - Consultar alumnos(./resourcer/img/n1-m1-alumnos-dse-cu02.wsb)

### UC3: Modificar datos académicos del alumno
![Secuencia UC3 - Modificar datos académicos del alumno](./resources/imgs/n1-m1-alumnos-dse-cu03.png)
Secuencia UC3 - Modificar datos académicos del alumno(./resourcer/img/n1-m1-alumnos-dse-cu03.wsb)

### UC4: Cambiar estatus / Dar de baja alumno
![Secuencia UC4 - Cambiar estatus / Dar de baja alumno](./resources/imgs/n1-m1-alumnos-dse-cu04.png)
Secuencia UC4 - Cambiar estatus / Dar de baja alumno(./resourcer/img/n1-m1-alumnos-dse-cu04.wsb)

### UC5: Consultar datos personales y académicos
![Secuencia UC5 - Consultar datos personales y académicos](./resources/imgs/n1-m1-alumnos-dse-cu05.png)
Secuencia UC5 - Consultar datos personales y académicos(./resourcer/img/n1-m1-alumnos-dse-cu05.wsb)

### UC6: Editar datos de contacto y domicilio
![Secuencia UC6 - Editar datos de contacto y domicilio](./resources/imgs/n1-m1-alumnos-dse-cu06.png)
Secuencia UC6 - Editar datos de contacto y domicilio(./resourcer/img/n1-m1-alumnos-dse-cu06.wsb)

### UC7: Consultar historial académico (Kárdex)
![Secuencia UC7 - Consultar historial académico (Kárdex)](./resources/imgs/n1-m1-alumnos-dse-cu07.png)
Secuencia UC7 - Consultar historial académico (Kárdex)(./resourcer/img/n1-m1-alumnos-dse-cu07.wsb)

### UC8: Descargar constancia de estudios (PDF)
![Secuencia UC8 - Descargar constancia de estudios (PDF)](./resources/imgs/n1-m1-alumnos-dse-cu08.png)
Secuencia UC8 - Descargar constancia de estudios (PDF)(./resourcer/img/n1-m1-alumnos-dse-cu08.wsb)

---

## Diagrama de Actividades

Detalla el flujo paso a paso en carriles (*swimlanes*) separando las acciones del usuario de las validaciones y procesos del sistema.

### UC1: Registrar alumno y generar matrícula
![Actividad UC1 - Registrar alumno y generar matrícula](./resources/imgs/n1-m1-alumnos-dac-cu01.png)
Actividad UC1 - Registrar alumno y generar matrícula(./resourcer/img/n1-m1-alumnos-dac-cu01.wsb)

### UC2: Consultar alumnos
![Actividad UC2 - Consultar alumnos](./resources/imgs/n1-m1-alumnos-dac-cu02.png)
Actividad UC2 - Consultar alumnos(./resourcer/img/n1-m1-alumnos-dac-cu02.wsb)

### UC3: Modificar datos académicos del alumno
![Actividad UC3 - Modificar datos académicos del alumno](./resources/imgs/n1-m1-alumnos-dac-cu03.png)
Actividad UC3 - Modificar datos académicos del alumno(./resourcer/img/n1-m1-alumnos-dac-cu03.wsb)

### UC4: Cambiar estatus / Dar de baja alumno
![Actividad UC4 - Cambiar estatus / Dar de baja alumno](./resources/imgs/n1-m1-alumnos-dac-cu04.png)
Actividad UC4 - Cambiar estatus / Dar de baja alumno(./resourcer/img/n1-m1-alumnos-dac-cu04.wsb)

### UC5: Consultar datos personales y académicos
![Actividad UC5 - Consultar datos personales y académicos](./resources/imgs/n1-m1-alumnos-dac-cu05.png)
Actividad UC5 - Consultar datos personales y académicos(./resourcer/img/n1-m1-alumnos-dac-cu05.wsb)

### UC6: Editar datos de contacto y domicilio
![Actividad UC6 - Editar datos de contacto y domicilio](./resources/imgs/n1-m1-alumnos-dac-cu06.png)
Actividad UC6 - Editar datos de contacto y domicilio(./resourcer/img/n1-m1-alumnos-dac-cu06.wsb)

### UC7: Consultar historial académico (Kárdex)
![Actividad UC7 - Consultar historial académico (Kárdex)](./resources/imgs/n1-m1-alumnos-dac-cu07.png)
Actividad UC7 - Consultar historial académico (Kárdex)(./resourcer/img/n1-m1-alumnos-dac-cu07.wsb)

### UC8: Descargar constancia de estudios (PDF)
![Actividad UC8 - Descargar constancia de estudios (PDF)](./resources/imgs/n1-m1-alumnos-dac-cu08.png)
Actividad UC8 - Descargar constancia de estudios (PDF)(./resourcer/img/n1-m1-alumnos-dac-cu08.wsb)

---

## Diagrama de Estados

### 1. Ciclo de vida del Alumno (Estatus Académico)

Muestra los estados del expediente (`Activo`, `Baja Temporal`, `Baja Definitiva` y `Egresado`) y las transiciones permitidas en `UC1` y `UC4` (reincorporación desde baja temporal, baja definitiva sin eliminar historial o egreso al completar el 100 % de créditos).

![Estados del Alumno](./resources/imgs/n1-m1-alumnos-des-alumno.png)
Estados del Alumno(./resourcer/img/n1-m1-alumnos-des-alumno.wsb)

### 2. Ciclo de vida de la Constancia de Estudios

Muestra el recorrido de una solicitud de constancia en `UC8`: `Solicitada` $\rightarrow$ `Validando` $\rightarrow$ `Generada` (asigna folio único) o `Rechazada` (alumno inactivo o sin inscripción vigente) $\rightarrow$ `Descargada`.

![Estados de la Constancia de Estudios](./resources/imgs/n1-m1-alumnos-des-constancia.png)
Estados de la Constancia de Estudios(./resourcer/img/n1-m1-alumnos-des-constancia.wsb)

---

## Diagrama de Clases

> [!IMPORTANT]
> El diagrama de clases completo del sistema se integra a nivel proyecto; aquí se muestran las clases y enumeración propias del módulo (`Alumno`, `EstatusAlumno`, `ConstanciaEstudios`, `BitacoraEstatus`) y su relación con las entidades externas (`Usuario`, `PeriodoEscolar`, `PlanEstudios`, `Inscripcion`, `Calificacion`).

![Diagrama de clases - Módulo Alumnos](./resources/imgs/n1-m1-alumnos-dcl.png)
Diagrama de clases - Módulo Alumnos(./resourcer/img/n1-m1-alumnos-dcl.wsb)

---

## Diccionario de Datos

A partir del análisis de los casos de uso (`UC1`–`UC8`), el diagrama de clases y los diagramas de estados/actividades, se documentan las estructuras de datos del módulo y se unifican sinónimos (como *Historial académico* y *Kárdex*) descartando conceptos genéricos del sistema o entidades externas (`Usuario`, `PeriodoEscolar`, `Inscripcion`, `PlanEstudios`, `Calificacion`).

### 1. Entidad: `ALUMNO`

**Descripción:** Expediente institucional y datos de contacto de cada estudiante. En el modelo de clases hereda de `Usuario` (`idUsuario`, `correoInstitucional`, `activo`).

| Nombre del campo | Tipo de dato | Longitud / Precisión | Restricciones | Valor por defecto | Descripción y Regla de negocio |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `id_alumno` | `INT` | `11` | `PK`, `FK`, `NOT NULL` | Autoincremental | Identificador del alumno (vinculado a `Usuario` en el modelo de clases). |
| `matricula` | `VARCHAR` | `15` | `UK`, `NOT NULL` | Generada al alta | Matrícula única generada en `UC1` (`RNF-02`). Solo lectura para el alumno. |
| `nombre` | `VARCHAR` | `80` | `NOT NULL` | N/A | Nombre(s) del alumno. Solo lectura para el alumno (`RF-05`, `RF-06`). |
| `apellidos` | `VARCHAR` | `100` | `NOT NULL` | N/A | Apellidos del alumno. Solo lectura para el alumno (`RF-05`, `RF-06`). |
| `curp` | `VARCHAR` | `18` | `UK`, `NOT NULL` | N/A | CURP de 18 caracteres. **Regla:** No puede duplicarse (`RNF-02`); solo lectura para el alumno. |
| `semestre` | `INT` | `2` | `NOT NULL`, `CHECK (> 0)` | `1` | Semestre actual. **Regla:** Mayor a 0; modificable solo por Control Escolar (`RF-03`). |
| `estatus` | `VARCHAR` | `20` | `NOT NULL` | `'ACTIVO'` | Estatus del alumno (`ACTIVO`, `BAJA_TEMPORAL`, `BAJA_DEFINITIVA`, `EGRESADO`). Nunca se borra físicamente (`RNF-03`). |
| `telefono` | `VARCHAR` | `15` | `NULL` | N/A | Teléfono de contacto editable por el alumno previa validación de formato (`RF-06`, `UC6`). |
| `correo_alterno` | `VARCHAR` | `100` | `NULL` | N/A | Correo alterno editable por el alumno previa validación de formato (`RF-06`, `UC6`). |
| `domicilio` | `VARCHAR` | `250` | `NULL` | N/A | Domicilio editable por el alumno (`RF-06`, `UC6`). |
| `promedio_general` | `DECIMAL` | `4,2` | `NULL` | N/A | Promedio general calculado a partir de calificaciones oficializadas (`UC7`). |
| `creditos_acumulados` | `INT` | `4` | `NOT NULL`, `CHECK (>= 0)` | `0` | Créditos acumulados del alumno (`UC7`). |

### 2. Entidad: `BITACORA_ESTATUS`

**Descripción:** Bitácora de cambios de estatus y bajas lógicas del alumno (`UC4`, `RNF-03`).

| Nombre del campo | Tipo de dato | Longitud / Precisión | Restricciones | Valor por defecto | Descripción y Regla de negocio |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `id_movimiento` | `INT` | `11` | `PK`, `NOT NULL` | Autoincremental | Identificador consecutivo del movimiento en bitácora. |
| `id_alumno` | `INT` | `11` | `FK`, `NOT NULL` | N/A | Referencia al alumno cuyo estatus cambió (`UC4`). |
| `estatus_anterior` | `VARCHAR` | `20` | `NOT NULL` | N/A | Estatus previo del alumno antes del cambio. |
| `estatus_nuevo` | `VARCHAR` | `20` | `NOT NULL` | N/A | Nuevo estatus asignado (`ACTIVO`, `BAJA_TEMPORAL`, `BAJA_DEFINITIVA`, `EGRESADO`). |
| `motivo` | `VARCHAR` | `250` | `NOT NULL` | N/A | Motivo capturado por Control Escolar al solicitar el cambio de estatus (`UC4`). |
| `fecha_movimiento` | `DATETIME` | — | `NOT NULL` | `CURRENT_TIMESTAMP` | Fecha y hora en que se registró el cambio en bitácora (`RNF-03`). |

### 3. Entidad: `CONSTANCIA_ESTUDIOS`

**Descripción:** Registro de solicitudes y constancias oficiales emitidas en PDF (`UC8`, `RF-08`).

| Nombre del campo | Tipo de dato | Longitud / Precisión | Restricciones | Valor por defecto | Descripción y Regla de negocio |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `id_constancia` | `INT` | `11` | `PK`, `NOT NULL` | Autoincremental | Identificador interno de la solicitud o constancia. |
| `id_alumno` | `INT` | `11` | `FK`, `NOT NULL` | N/A | Alumno solicitante. **Regla:** Debe estar `ACTIVO` y contar con inscripción vigente en el periodo activo (`UC8`). |
| `folio` | `VARCHAR` | `30` | `UK`, `NULL` | N/A | Folio único asignado al generarse el PDF (`RF-08`). |
| `fecha_emision` | `DATETIME` | — | `NULL` | N/A | Fecha y hora de emisión de la constancia. |
| `ciclo_vigente` | `VARCHAR` | `20` | `NOT NULL` | N/A | Clave o identificador del periodo/ciclo escolar vigente validado al emitir (`UC8`). |

### Criterios de Calidad de Datos

- **Integridad y unicidad:** `PK`, `FK` y unicidad (`UK`) en `matricula` y `curp` (`RNF-02`), así como en `folio` cuando se emite la constancia.
- **Consistencia e historial:** Ningún alumno se elimina físicamente; los cambios de estatus se guardan con su motivo y fecha en `BITACORA_ESTATUS` (`RNF-03`).
- **Validez y dominio:** Validación de formato de teléfono y correo en `UC6`, control de transiciones de estatus permitidas en `UC4` y verificación de estatus + inscripción vigente en `UC8`.

---

## Integración con Otros Módulos

| Módulo Relacionado | Tipo de Interacción | Datos Intercambiados |
| :--- | :--- | :--- |
| **Inicio de Sesión** | Herencia / Precondición | `Usuario` (`idUsuario`, `correoInstitucional`, `activo`) y rol (`Alumno` o `Control Escolar`). |
| **Módulo 2: Periodo** | Consulta | `PeriodoEscolar` (`clavePeriodo`, `activo`) para validar el periodo vigente en `UC8`. |
| **Módulo 2: Inscripciones** | Bidireccional | Expone el estatus del alumno y consulta `Inscripcion` (`folio`, `estado`) para verificar inscripción vigente en `UC8`. |
| **Módulo 4: Asignaturas** | Consulta | `PlanEstudios` (`clavePlan`, `nombreCarrera`, `creditosTotales`) para validar el plan en `UC3` y calcular porcentaje de avance en `UC7`. |
| **Módulo 8: Calificaciones** | Consulta | `Calificacion` (`valor`, `oficializada`) por periodo para armar el Kárdex y calcular promedio general en `UC7`. |

---

## Requerimientos No Funcionales

- **RNF-01 (Control de acceso por rol):** Solo Control Escolar puede dar de alta alumnos, editar datos académicos o cambiar estatus; el alumno solo consulta su propio expediente y edita sus datos de contacto.
- **RNF-02 (Unicidad e integridad):** El sistema debe impedir el registro de matrículas o CURP duplicadas en el padrón estudiantil.
- **RNF-03 (Conservación histórica / Baja lógica):** Ningún expediente estudiantil se elimina físicamente; toda baja queda asentada en `BitacoraEstatus`.
- **RNF-04 (Tiempo de respuesta en consultas):** La búsqueda de expedientes y la carga del Kárdex deben responder en menos de 3 segundos en condiciones normales.
- **RNF-05 (Generación rápida de PDF):** La emisión y descarga de constancias oficiales en PDF no debe exceder los 3 segundos.
- **RNF-06 (Disponibilidad):** El módulo debe garantizar una disponibilidad mínima del 99% durante periodos de inscripción y trámites escolares.
- **RNF-07 (Diseño responsivo):** La interfaz web debe adaptarse correctamente a computadoras de escritorio, tabletas y teléfonos móviles.
- **RNF-08 (Usabilidad y accesibilidad):** La interfaz debe diferenciar visualmente los campos institucionales de solo lectura frente a los campos editables por el alumno.

---

## VII. Interfaz de Usuario (Wireframes / Mockups)

La interfaz sigue un diseño responsivo (`RNF-07`) y separa visualmente los campos institucionales de solo lectura frente a los campos editables por el alumno (`RNF-08`), mostrando mensajes claros cuando hay validaciones o restricciones.

| Vista / Pantalla | Casos de Uso | Rol Destinatario | Elementos Clave |
| :--- | :--- | :--- | :--- |
| **Alta de Alumno y Matrícula** | `UC1` | Control Escolar / Administrador | Campos de datos personales, CURP y carrera/plan; validación de obligatorios y CURP duplicada; confirmación con matrícula asignada y estatus `Activo`. |
| **Padrón y Expediente de Alumnos** | `UC2`, `UC3`, `UC4` | Control Escolar / Administrador | Búsqueda por matrícula, nombre o carrera; tabla de resultados; edición de carrera, plan o semestre (`UC3`); cambio de estatus con motivo y bitácora (`UC4`). |
| **Mi Perfil y Datos de Contacto** | `UC5`, `UC6` | Alumno | Datos institucionales en solo lectura (`matrícula`, `CURP`, `nombre`, `apellidos`, `semestre`, `estatus`) y edición de `teléfono`, `correo alterno` y `domicilio` con validación de formato. |
| **Historial Académico (Kárdex)** | `UC7` | Alumno | Materias ordenadas por periodo con calificaciones oficializadas, créditos acumulados, porcentaje de avance y promedio general (o mensaje si aún no hay historial oficial). |
| **Constancia de Estudios (PDF)** | `UC8` | Alumno | Botón/vista de descarga de constancia; validación de estatus `Activo` e inscripción vigente en el periodo actual; descarga del PDF con folio único o aviso de restricción. |

---

## VIII. Autorización y Permisos del Módulo

El acceso a cada operación depende de la sesión autenticada y del rol del usuario (`RNF-01`):

| Operación / Caso de Uso | Control Escolar / Administrador | Alumno | No autenticado |
| :--- | :---: | :---: | :---: |
| **`UC1`:** Registrar alumno y generar matrícula (`RF-01`) | Permitido | Denegado | Denegado |
| **`UC2`:** Consultar alumnos (`RF-02`) | Permitido | Denegado | Denegado |
| **`UC3`:** Modificar datos académicos (`RF-03`) | Permitido | Denegado | Denegado |
| **`UC4`:** Cambiar estatus / Dar de baja lógica (`RF-04`) | Permitido | Denegado | Denegado |
| **`UC5`:** Consultar datos personales y académicos (`RF-05`) | N/A | Permitido *(solo su expediente)* | Denegado |
| **`UC6`:** Editar teléfono, correo alterno y domicilio (`RF-06`) | Denegado | Permitido *(solo contacto propio)* | Denegado |
| **`UC7`:** Consultar Kárdex (`RF-07`) | Denegado | Permitido *(solo su historial)* | Denegado |
| **`UC8`:** Descargar constancia de estudios PDF (`RF-08`) | Denegado | Permitido *(si está `Activo` y con inscripción vigente)* | Denegado |

- El alumno solo puede consultar o modificar su propia información; no puede ver expedientes de otros alumnos ni alterar datos institucionales desde `UC6`.
- En `UC8`, además del rol `Alumno`, se exige estatus `Activo`, periodo escolar activo e inscripción vigente.

---

## IX. Glosario, Abreviaturas y Nomenclaturas

### Glosario

- **Matrícula:** Identificador único asignado al alumno al registrarlo en el sistema (`UC1`).
- **Kárdex:** Resumen del historial académico del estudiante con calificaciones oficializadas, créditos acumulados, porcentaje de avance y promedio general.
- **Constancia de estudios:** Documento oficial en PDF con folio único que acredita el estatus activo y la inscripción vigente del alumno en el periodo actual.
- **Baja lógica:** Cambio de estatus a `Baja temporal` o `Baja definitiva` asentado en bitácora sin eliminar el expediente ni su historial de la base de datos.

### Abreviaturas

- **RF / RNF:** Requerimiento Funcional / Requerimiento No Funcional.
- **UC:** Caso de Uso.
- **CURP:** Clave Única de Registro de Población.
- **PDF:** *Portable Document Format*.
- **PK / FK / UK:** Llave Primaria / Llave Foránea / Restricción de Unicidad.
- **UML:** *Unified Modeling Language*.

### Nomenclaturas del Módulo

- **Requerimientos y casos de uso:** `RF-01`–`RF-08`, `RNF-01`–`RNF-08` y `UC1`–`UC8`.
- **Archivos de diagramas (`resources/imgs/n1-m1-alumnos-...` y `resourcer/img/n1-m1-alumnos-...`):**
  - `dcu`: Diagrama de Casos de Uso (`n1-m1-alumnos-dcu.png`, `n1-m1-alumnos-dcu.wsb`).
  - `dco`: Diagrama de Componentes (`n1-m1-alumnos-dco-cu01.png` a `cu08.png` / `.wsb`).
  - `dse`: Diagrama de Secuencia (`n1-m1-alumnos-dse-cu01.png` a `cu08.png` / `.wsb`).
  - `dac`: Diagrama de Actividades (`n1-m1-alumnos-dac-cu01.png` a `cu08.png` / `.wsb`).
  - `des`: Diagrama de Estados (`n1-m1-alumnos-des-alumno.png`, `n1-m1-alumnos-des-constancia.png` / `.wsb`).
  - `dcl`: Diagrama de Clases (`n1-m1-alumnos-dcl.png`, `n1-m1-alumnos-dcl.wsb`).

---

## X. Referencias Bibliográficas
1. PlantUML. *PlantUML Language Reference Guide*. Disponible en: https://plantuml.com/