# Módulo 11: Usuarios

> Equipo 4 · Documentación de nivel 1

# Tabla de contenido

- [Resumen](#resumen)
- [Definición del concepto principal](#definición-del-concepto-principal)
- [Datos y metadatos](#datos-y-metadatos)
- [Objetivo y alcance](#objetivo-y-alcance)
- [Requerimientos funcionales](#requerimientos-funcionales)
- [Actores](#actores)
- [Roles y permisos](#roles-y-permisos)
- [Diagrama de contexto](#diagrama-de-contexto)
- [Diagrama de casos de uso](#diagrama-de-casos-de-uso)
- [Diagramas de componentes](#diagramas-de-componentes)
- [Diagramas de actividades](#diagramas-de-actividades)
- [Diagramas de secuencia](#diagramas-de-secuencia)
- [Diagramas de estados](#diagramas-de-estados)
- [Diagrama de clases](#diagrama-de-clases)
- [Diccionario de datos](#diccionario-de-datos)
- [Catálogos](#catálogos)
- [Glosario y abreviaturas](#glosario-y-abreviaturas)
- [Requerimientos no funcionales](#requerimientos-no-funcionales)

# Resumen

El módulo de Usuarios administra las cuentas, los roles y los permisos que determinan el acceso al Sistema de Control Escolar. Proporciona las autorizaciones que consulta el Menú y conserva los datos comunes de cada usuario.

# Definición del concepto principal

Un **usuario** es una persona identificada en el sistema. Su **cuenta** reúne sus datos comunes y su estado de acceso; no se crea una segunda entidad `CuentaUsuario`. Un **rol** agrupa permisos. Un **permiso** indica qué acción se permite en un **módulo** o función: lectura (R), escritura (W) o acceso y ejecución (X). El **tipo de acceso** expresa esa acción; no equivale a un rol.

`Alumno`, `Profesor`, `Coordinador académico`, `Personal de control escolar`, `Administrador escolar`, `Secretaria` y `Directivo` heredan de `Usuario` en el [diagrama general de actores](../architecture/diagrams/nivel-0-contexto/n0-sistema-actores.wsd). El Profesor con función de aplicador hereda de Profesor.

# Datos y metadatos

Los datos comunes pertenecen a `Usuario`. Matrícula, número de empleado y datos académicos se conservan en los módulos de Alumno o Profesor, vinculados por `idUsuario`.

| Dato | Tipo conceptual | Descripción | Regla o condición |
|---|---|---|---|
| Identificador | INT | Distingue la cuenta. | Único y estable. |
| Nombre completo | Texto | Nombre que se muestra en el sistema. | Obligatorio. |
| Correo institucional | Texto | Medio institucional de contacto y acceso. | Único y obligatorio. |
| Identificador institucional | Referencia externa | Matrícula o número de empleado, cuando aplique. | Se obtiene del módulo del perfil; no se duplica aquí. |
| Estado de cuenta | Enumeración | Indica si la cuenta está habilitada, deshabilitada o en un estado temporal de acceso. | Usuarios administra habilitación; Inicio de Sesión controla bloqueo y recuperación. |
| Roles asignados | Relación | Roles activos del usuario. | Un usuario puede tener varios roles sin duplicados. |
| Permisos efectivos | Resultado calculado | Unión de permisos de sus roles activos. | No se guardan como asignación directa al usuario. |

El módulo de Inicio de Sesión administra la credencial, los intentos fallidos y las sesiones. La contraseña nunca se conserva en texto plano.

# Objetivo y alcance

El objetivo es registrar cuentas y mantener sus autorizaciones. El Administrador escolar consulta, registra, modifica, habilita y deshabilita usuarios; también asigna y retira roles y configura sus permisos.

La desactivación cumple la baja lógica cuando existen inscripciones, calificaciones u otras referencias. Una cuenta creada por error solo podría eliminarse físicamente si se comprueba que no tiene dependencias y existe autorización institucional; el caso de uso documentado conserva la cuenta y su historial.

**Integración entre módulos**

| Módulo | Información compartida | Responsabilidad |
|---|---|---|
| Inicio de Sesión | Identidad, estado y sesión. | Autentica, bloquea temporalmente, recupera credenciales y cierra sesiones. |
| Usuarios | Permisos efectivos por `idUsuario`, `claveModulo`, `claveFuncion` y tipo R, W o X. | Administra cuentas y autorizaciones. |
| Menú | Consulta módulos y funciones permitidos. | Presenta opciones; no concede permisos. |
| Módulos académicos | `idUsuario` y permisos requeridos. | Validan cada operación y conservan sus datos propios. |

El permiso ausente se deniega. Abrir un módulo con X no concede por sí solo lectura R ni escritura W. Los permisos se asignan a roles; el usuario los recibe por sus roles activos.

# Requerimientos funcionales

Cada requerimiento corresponde al caso de uso con el mismo número.

| ID | Caso de uso | Requerimiento |
|---|---|---|
| RF-01 | CU-01 Consultar usuarios | El administrador consulta las cuentas y su estado dentro del ámbito autorizado. |
| RF-02 | CU-02 Buscar y filtrar usuarios | El administrador busca cuentas por criterios válidos sin consultar datos ajenos a su ámbito. |
| RF-03 | CU-03 Registrar usuario | El administrador registra una cuenta y le asigna un rol permitido; Inicio de Sesión administra la credencial. |
| RF-04 | CU-04 Modificar usuario | El administrador modifica datos comunes sin cambiar la información académica del Alumno o Profesor. |
| RF-05 | CU-05 Activar o desactivar usuario | El administrador habilita o deshabilita una cuenta; la baja lógica conserva sus referencias. |
| RF-06 | CU-06 Consultar roles y permisos | Cada usuario consulta sus autorizaciones; el administrador puede revisar las de una cuenta autorizada. |
| RF-07 | CU-07 Asignar o modificar roles | El administrador asigna roles existentes a una cuenta; no concede permisos directos al usuario. |
| RF-08 | CU-08 Asignar o modificar permisos | El administrador configura permisos por rol para un módulo o una funcionalidad. |
| RF-09 | CU-09 Retirar roles o permisos | El administrador retira una asignación; la cuenta y los registros académicos permanecen. |
| RF-10 | CU-10 Consultar módulos autorizados | El usuario consulta los módulos a los que puede acceder; el Menú utiliza la misma respuesta. |

# Actores

| Actor | ¿Qué representa? | Participación |
|---|---|---|
| **Administrador escolar** | Usuario responsable de las cuentas y autorizaciones. | Ejecuta las funciones administrativas dentro de su ámbito. |
| **Usuario autenticado** | Cuenta con sesión vigente. | Consulta únicamente sus propias autorizaciones y módulos permitidos. |

Alumno, Profesor y los demás perfiles son **usuarios administrados**. No reciben permisos de administración de cuentas por el mero hecho de aparecer en el catálogo.

# Roles y permisos

**Permitido** indica que el actor puede iniciar el caso de uso dentro de su ámbito; **No permitido** deniega el acceso. La columna de Administrador escolar presupone sesión y autorización vigentes.

| Caso de uso | Usuario autenticado | Administrador escolar |
|---|---|---|
| CU-01 Consultar usuarios | No permitido | Permitido |
| CU-02 Buscar y filtrar usuarios | No permitido | Permitido |
| CU-03 Registrar usuario | No permitido | Permitido |
| CU-04 Modificar usuario | No permitido | Permitido |
| CU-05 Activar o desactivar usuario | No permitido | Permitido |
| CU-06 Consultar roles y permisos | Permitido | Permitido |
| CU-07 Asignar o modificar roles | No permitido | Permitido |
| CU-08 Asignar o modificar permisos | No permitido | Permitido |
| CU-09 Retirar roles o permisos | No permitido | Permitido |
| CU-10 Consultar módulos autorizados | Permitido | Permitido |

| Permiso | Significado | Regla de uso |
|---|---|---|
| R — Lectura | Consultar información. | Requiere también acceso X al módulo. |
| W — Escritura | Registrar o modificar información. | Requiere X y la validación del módulo dueño. |
| X — Acceso o ejecución | Abrir un módulo o una función. | No concede todas sus operaciones. |

| Permiso | Ejemplo en Asignaturas/Materias |
|---|---|
| R — Lectura | Consultar el mapa curricular. |
| W — Escritura | Registrar o modificar una asignatura, si el rol está autorizado. |
| X — Acceso o ejecución | Abrir el módulo de Asignaturas/Materias. |

Tener X permite entrar al módulo, pero no concede automáticamente R ni W para sus funciones.

Los demás módulos se registran mediante una clave compartida. Cada equipo define los permisos de sus funciones; Usuarios conserva las asignaciones por rol sin inventar autorizaciones ajenas.

# Diagrama de contexto

El contexto muestra a quienes administran o consultan cuentas y las dependencias con Inicio de Sesión, Menú y los perfiles académicos.

**Código fuente:** [Contexto de Usuarios](../architecture/diagrams/nivel-1-modulos/n1-usuarios-contexto.wsd)

![Contexto de Usuarios](../architecture/diagrams/nivel-1-modulos/n1-usuarios-contexto.png)

# Diagrama de casos de uso

Los casos de uso distinguen la administración escolar de las consultas propias del usuario autenticado.

**Código fuente:** [Casos de uso de Usuarios](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dcu.wsd)

![Casos de uso de Usuarios](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dcu.png)

# Diagramas de componentes

La vista general separa la gestión de cuentas, la autorización y el acceso a datos.

**Código fuente:** [Componentes de Usuarios](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dco.wsd)

![Componentes de Usuarios](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dco.png)

Cada vista muestra los componentes necesarios para el caso de uso.

## CU-01: Consultar usuarios

Muestra la interfaz, el servicio y las dependencias que participan en la consulta del listado de cuentas.

**Código fuente:** [Diagrama de componentes CU-01](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dco-cu01.wsd)

![Diagrama de componentes CU-01](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dco-cu01.png)

## CU-02: Buscar y filtrar usuarios

Muestra la interfaz, el servicio y las dependencias que participan en la búsqueda de usuarios por criterios.

**Código fuente:** [Diagrama de componentes CU-02](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dco-cu02.wsd)

![Diagrama de componentes CU-02](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dco-cu02.png)

## CU-03: Registrar usuario

Muestra la interfaz, el servicio y las dependencias que participan en el registro de una cuenta y su rol inicial.

**Código fuente:** [Diagrama de componentes CU-03](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dco-cu03.wsd)

![Diagrama de componentes CU-03](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dco-cu03.png)

## CU-04: Modificar usuario

Muestra la interfaz, el servicio y las dependencias que participan en la modificación de los datos comunes.

**Código fuente:** [Diagrama de componentes CU-04](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dco-cu04.wsd)

![Diagrama de componentes CU-04](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dco-cu04.png)

## CU-05: Activar o desactivar usuario

Muestra la interfaz, el servicio y las dependencias que participan en la activación o desactivación de una cuenta.

**Código fuente:** [Diagrama de componentes CU-05](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dco-cu05.wsd)

![Diagrama de componentes CU-05](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dco-cu05.png)

## CU-06: Consultar roles y permisos

Muestra la interfaz, el servicio y las dependencias que participan en la consulta de roles y permisos propios.

**Código fuente:** [Diagrama de componentes CU-06](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dco-cu06.wsd)

![Diagrama de componentes CU-06](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dco-cu06.png)

## CU-07: Asignar o modificar roles

Muestra la interfaz, el servicio y las dependencias que participan en la asignación de un rol a una cuenta.

**Código fuente:** [Diagrama de componentes CU-07](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dco-cu07.wsd)

![Diagrama de componentes CU-07](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dco-cu07.png)

## CU-08: Asignar o modificar permisos

Muestra la interfaz, el servicio y las dependencias que participan en la configuración de permisos de un rol.

**Código fuente:** [Diagrama de componentes CU-08](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dco-cu08.wsd)

![Diagrama de componentes CU-08](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dco-cu08.png)

## CU-09: Retirar roles o permisos

Muestra la interfaz, el servicio y las dependencias que participan en el retiro de un rol o permiso.

**Código fuente:** [Diagrama de componentes CU-09](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dco-cu09.wsd)

![Diagrama de componentes CU-09](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dco-cu09.png)

## CU-10: Consultar módulos autorizados

Muestra la interfaz, el servicio y las dependencias que participan en la consulta de módulos autorizados.

**Código fuente:** [Diagrama de componentes CU-10](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dco-cu10.wsd)

![Diagrama de componentes CU-10](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dco-cu10.png)

# Diagramas de actividades

Los flujos comienzan en el menú principal con una sesión válida.

## CU-01: Consultar usuarios

Ordena los pasos de la consulta del listado de cuentas y la validación de el permiso de lectura y el ámbito del administrador.

**Código fuente:** [Diagrama de actividades CU-01](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dac-cu01.wsd)

![Diagrama de actividades CU-01](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dac-cu01.png)

## CU-02: Buscar y filtrar usuarios

Ordena los pasos de la búsqueda de usuarios por criterios y la validación de los filtros y el ámbito de consulta.

**Código fuente:** [Diagrama de actividades CU-02](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dac-cu02.wsd)

![Diagrama de actividades CU-02](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dac-cu02.png)

## CU-03: Registrar usuario

Ordena los pasos de el registro de una cuenta y su rol inicial y la validación de el correo único y el rol autorizado.

**Código fuente:** [Diagrama de actividades CU-03](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dac-cu03.wsd)

![Diagrama de actividades CU-03](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dac-cu03.png)

## CU-04: Modificar usuario

Ordena los pasos de la modificación de los datos comunes y la validación de la cuenta y los datos capturados.

**Código fuente:** [Diagrama de actividades CU-04](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dac-cu04.wsd)

![Diagrama de actividades CU-04](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dac-cu04.png)

## CU-05: Activar o desactivar usuario

Ordena los pasos de la activación o desactivación de una cuenta y la validación de la autorización y la conservación del historial.

**Código fuente:** [Diagrama de actividades CU-05](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dac-cu05.wsd)

![Diagrama de actividades CU-05](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dac-cu05.png)

## CU-06: Consultar roles y permisos

Ordena los pasos de la consulta de roles y permisos propios y la validación de la identidad y el alcance de la consulta.

**Código fuente:** [Diagrama de actividades CU-06](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dac-cu06.wsd)

![Diagrama de actividades CU-06](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dac-cu06.png)

## CU-07: Asignar o modificar roles

Ordena los pasos de la asignación de un rol a una cuenta y la validación de la cuenta, el rol y la ausencia de duplicados.

**Código fuente:** [Diagrama de actividades CU-07](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dac-cu07.wsd)

![Diagrama de actividades CU-07](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dac-cu07.png)

## CU-08: Asignar o modificar permisos

Ordena los pasos de la configuración de permisos de un rol y la validación de el módulo y el tipo R, W o X.

**Código fuente:** [Diagrama de actividades CU-08](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dac-cu08.wsd)

![Diagrama de actividades CU-08](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dac-cu08.png)

## CU-09: Retirar roles o permisos

Ordena los pasos de el retiro de un rol o permiso y la validación de la existencia del vínculo y la autorización.

**Código fuente:** [Diagrama de actividades CU-09](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dac-cu09.wsd)

![Diagrama de actividades CU-09](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dac-cu09.png)

## CU-10: Consultar módulos autorizados

Ordena los pasos de la consulta de módulos autorizados y la validación de la sesión y el permiso X efectivo.

**Código fuente:** [Diagrama de actividades CU-10](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dac-cu10.wsd)

![Diagrama de actividades CU-10](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dac-cu10.png)

# Diagramas de secuencia

Las secuencias muestran las consultas y las respuestas, incluidos los resultados alternativos.

## CU-01: Consultar usuarios

Sigue las solicitudes y respuestas entre componentes durante la consulta del listado de cuentas.

**Código fuente:** [Diagrama de secuencia CU-01](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dse-cu01.wsd)

![Diagrama de secuencia CU-01](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dse-cu01.png)

## CU-02: Buscar y filtrar usuarios

Sigue las solicitudes y respuestas entre componentes durante la búsqueda de usuarios por criterios.

**Código fuente:** [Diagrama de secuencia CU-02](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dse-cu02.wsd)

![Diagrama de secuencia CU-02](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dse-cu02.png)

## CU-03: Registrar usuario

Sigue las solicitudes y respuestas entre componentes durante el registro de una cuenta y su rol inicial.

**Código fuente:** [Diagrama de secuencia CU-03](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dse-cu03.wsd)

![Diagrama de secuencia CU-03](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dse-cu03.png)

## CU-04: Modificar usuario

Sigue las solicitudes y respuestas entre componentes durante la modificación de los datos comunes.

**Código fuente:** [Diagrama de secuencia CU-04](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dse-cu04.wsd)

![Diagrama de secuencia CU-04](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dse-cu04.png)

## CU-05: Activar o desactivar usuario

Sigue las solicitudes y respuestas entre componentes durante la activación o desactivación de una cuenta.

**Código fuente:** [Diagrama de secuencia CU-05](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dse-cu05.wsd)

![Diagrama de secuencia CU-05](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dse-cu05.png)

## CU-06: Consultar roles y permisos

Sigue las solicitudes y respuestas entre componentes durante la consulta de roles y permisos propios.

**Código fuente:** [Diagrama de secuencia CU-06](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dse-cu06.wsd)

![Diagrama de secuencia CU-06](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dse-cu06.png)

## CU-07: Asignar o modificar roles

Sigue las solicitudes y respuestas entre componentes durante la asignación de un rol a una cuenta.

**Código fuente:** [Diagrama de secuencia CU-07](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dse-cu07.wsd)

![Diagrama de secuencia CU-07](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dse-cu07.png)

## CU-08: Asignar o modificar permisos

Sigue las solicitudes y respuestas entre componentes durante la configuración de permisos de un rol.

**Código fuente:** [Diagrama de secuencia CU-08](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dse-cu08.wsd)

![Diagrama de secuencia CU-08](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dse-cu08.png)

## CU-09: Retirar roles o permisos

Sigue las solicitudes y respuestas entre componentes durante el retiro de un rol o permiso.

**Código fuente:** [Diagrama de secuencia CU-09](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dse-cu09.wsd)

![Diagrama de secuencia CU-09](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dse-cu09.png)

## CU-10: Consultar módulos autorizados

Sigue las solicitudes y respuestas entre componentes durante la consulta de módulos autorizados.

**Código fuente:** [Diagrama de secuencia CU-10](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dse-cu10.wsd)

![Diagrama de secuencia CU-10](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dse-cu10.png)

# Diagramas de estados

La cuenta puede habilitarse o deshabilitarse por el Administrador escolar. El bloqueo y la recuperación son estados temporales controlados por Inicio de Sesión.

**Código fuente:** [Estados de cuenta de Usuario](../architecture/diagrams/nivel-1-modulos/n1-usuarios-des-cuenta.wsd)

![Estados de cuenta de Usuario](../architecture/diagrams/nivel-1-modulos/n1-usuarios-des-cuenta.png)

# Diagrama de clases

El modelo reutiliza `Usuario` y su herencia, y relaciona cuentas, roles y permisos mediante asignaciones sin duplicados.

**Código fuente:** [Clases de Usuarios](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dcl.wsd)

![Clases de Usuarios](../architecture/diagrams/nivel-1-modulos/n1-usuarios-dcl.png)

## Clases del módulo

| Clase | Descripción |
|---|---|
| `Usuario` | Identidad común, estado y datos compartidos. |
| `Rol` | Conjunto administrable de permisos. |
| `Permiso` | Operación R, W o X sobre un módulo o función. |
| `UsuarioRol` | Asignación de un rol a un usuario. |
| `RolPermiso` | Asignación de un permiso a un rol. |

## Relaciones entre clases

| Relación | Multiplicidad UML | Explicación |
|---|---|---|
| `Usuario` — `UsuarioRol` — `Rol` | 1 a 0..* por extremo | Un usuario puede tener varios roles y un rol puede asignarse a varios usuarios. |
| `Rol` — `RolPermiso` — `Permiso` | 1 a 0..* por extremo | Los permisos se conceden mediante roles. |
| `Usuario` — perfiles | Herencia | Alumno, Profesor y Administrador escolar comparten la identidad de Usuario. |

## Operaciones del modelo

| Operación | Acción y resultado |
|---|---|
| `registrarUsuario()` / `modificarUsuario()` | Crea o actualiza datos comunes tras validar autorización y unicidad. |
| `activarUsuario()` / `desactivarUsuario()` | Cambia la habilitación y conserva las referencias. |
| `asignarRol()` / `retirarRol()` | Cambia los roles de una cuenta. |
| `asignarPermiso()` / `retirarPermiso()` | Cambia permisos de un rol, no de una cuenta directamente. |
| `consultarPermisos()` / `verificarPermiso()` | Obtiene o comprueba permisos efectivos. |

## Ejemplo ficticio

Los datos de las tablas son ficticios. `M4` identifica al módulo numerado de Asignaturas/Materias y `CU-01` a Consultar mapa curricular; son referencias documentales, no claves técnicas oficiales del catálogo.

**Usuario**

| Atributo | Valor |
|---|---|
| idUsuario | 101 |
| nombreCompleto | Alex Rivera |
| correo | alex@example.org |
| estado | Habilitada |

**Rol**

| Atributo | Valor |
|---|---|
| idRol | 1 |
| clave | ALUMNO |
| nombre | Alumno |
| activo | Verdadero |

**Permiso**

| idPermiso | claveModulo | claveFuncion | tipo |
|---|---|---|---|
| 400 | M4 | Cadena vacía | X |
| 401 | M4 | CU-01 | R |

**UsuarioRol**

| idUsuario | idRol |
|---|---|
| 101 | 1 |

**RolPermiso**

| idRol | idPermiso |
|---|---|
| 1 | 400 |
| 1 | 401 |

El administrador registra a Alex y le asigna el rol Alumno. Mediante `UsuarioRol`, Alex recibe los permisos X y R que `RolPermiso` asocia con ese rol: puede entrar a M4 y consultar el mapa curricular, pero no registrar asignaturas. Si intenta abrir una función sin autorización, se deniega el acceso. Al retirar el rol, esas opciones dejan de estar disponibles, salvo que otro rol activo conserve los mismos permisos. Si la cuenta se deshabilita, sus registros académicos permanecen.

# Diccionario de datos

El diccionario de datos describe los campos persistentes del módulo, sus tipos, restricciones y reglas de negocio.

- **PK (Primary Key):** clave primaria.
- **FK (Foreign Key):** clave foránea.
- **NOT NULL:** campo obligatorio.
- **UNIQUE:** valor o combinación que no puede repetirse.
- **CHECK:** condición que debe cumplir un dato.
- **NULL:** ausencia de valor.
- **N/A:** no aplica o no se ha definido un valor por defecto.

## Usuario

- **Entidad:** Usuario.
- **Descripción:** Guarda la identidad común y el estado de la cuenta.

| Nombre del campo | Tipo de dato | Longitud | Restricciones | Valor por defecto | Descripción y regla de negocio |
|---|---|---|---|---|---|
| idUsuario | INT | N/A | PK, NOT NULL | Autoincremental | Identificador compartido con otros módulos. |
| nombreCompleto | VARCHAR | N/A | NOT NULL | N/A | Nombre común mostrado en el sistema; longitud institucional por acordar. |
| correo | VARCHAR | N/A | UNIQUE, NOT NULL | N/A | Correo institucional; longitud y formato por acordar. |
| estado | ENUM | N/A | NOT NULL, CHECK (Habilitada, Deshabilitada, Bloqueada, EnRecuperacion) | Habilitada | Usuarios cambia habilitación; Inicio de Sesión controla los estados temporales. |

## Rol

- **Entidad:** Rol.
- **Descripción:** Agrupa permisos asignables a usuarios.

| Nombre del campo | Tipo de dato | Longitud | Restricciones | Valor por defecto | Descripción y regla de negocio |
|---|---|---|---|---|---|
| idRol | INT | N/A | PK, NOT NULL | Autoincremental | Identificador del rol. |
| clave | VARCHAR | N/A | UNIQUE, NOT NULL | N/A | Clave estable del rol; longitud por acordar. |
| nombre | VARCHAR | N/A | NOT NULL | N/A | Nombre mostrado al administrador. |
| activo | BOOLEAN | N/A | NOT NULL | TRUE | Los roles inactivos no conceden permisos. |

## Permiso

- **Entidad:** Permiso.
- **Descripción:** Define una acción autorizable sobre un módulo o función.

| Nombre del campo | Tipo de dato | Longitud | Restricciones | Valor por defecto | Descripción y regla de negocio |
|---|---|---|---|---|---|
| idPermiso | INT | N/A | PK, NOT NULL | Autoincremental | Identificador del permiso. |
| claveModulo | VARCHAR | N/A | NOT NULL | N/A | Clave del módulo acordada en el catálogo compartido. |
| claveFuncion | VARCHAR | N/A | NOT NULL, UNIQUE (claveModulo, claveFuncion, tipo) | N/A | Clave de la función; cadena vacía para permiso general de módulo. |
| tipo | ENUM | N/A | NOT NULL, CHECK (R, W, X) | N/A | Lectura, escritura o acceso y ejecución. |

## UsuarioRol

- **Entidad:** UsuarioRol.
- **Descripción:** Asocia usuarios con roles sin repetir asignaciones.

| Nombre del campo | Tipo de dato | Longitud | Restricciones | Valor por defecto | Descripción y regla de negocio |
|---|---|---|---|---|---|
| idUsuario | INT | N/A | PK compuesta, FK Usuario, NOT NULL | N/A | Usuario que recibe el rol. |
| idRol | INT | N/A | PK compuesta, FK Rol, NOT NULL | N/A | Rol asignado. |

## RolPermiso

- **Entidad:** RolPermiso.
- **Descripción:** Asocia roles con permisos sin repetir asignaciones.

| Nombre del campo | Tipo de dato | Longitud | Restricciones | Valor por defecto | Descripción y regla de negocio |
|---|---|---|---|---|---|
| idRol | INT | N/A | PK compuesta, FK Rol, NOT NULL | N/A | Rol configurado. |
| idPermiso | INT | N/A | PK compuesta, FK Permiso, NOT NULL | N/A | Permiso concedido al rol. |

La credencial y los intentos fallidos pertenecen a Inicio de Sesión; este diccionario no duplica su diseño.

# Catálogos

El diagrama muestra los roles, tipos de permiso, estados de cuenta y referencia a módulos.

**Código fuente:** [Catálogos de Usuarios](../architecture/diagrams/nivel-1-modulos/n1-usuarios-catalogos.wsd)

![Catálogos de Usuarios](../architecture/diagrams/nivel-1-modulos/n1-usuarios-catalogos.png)

## Roles

Los roles son configurables por el Administrador escolar. La tabla presenta ejemplos basados en los perfiles del diagrama general de actores; no es una lista cerrada ni afirma que todos estén configurados actualmente como roles.

| Rol o perfil de referencia | Descripción |
|---|---|
| Alumno | Consulta información y realiza trámites académicos autorizados. |
| Profesor | Realiza las actividades académicas que le corresponden. |
| Profesor con función de aplicador | Profesor que también participa en la aplicación de evaluaciones. |
| Coordinador académico | Gestiona las funciones académicas autorizadas. |
| Personal de control escolar | Atiende los procesos escolares asignados. |
| Administrador escolar | Administra cuentas y autorizaciones. |
| Secretaria | Consulta o atiende las funciones asignadas a su perfil. |
| Directivo | Consulta la información autorizada para su función. |

## Tipos de permiso

El dominio cerrado contiene **R**, **W** y **X**, definidos en la matriz de permisos. La ausencia de un permiso equivale a denegación.

## Estados de cuenta

| Valor | Responsable | Significado |
|---|---|---|
| Habilitada | Usuarios | Cuenta disponible para autenticación. |
| Deshabilitada | Usuarios | Cuenta conservada sin acceso. |
| Bloqueada | Inicio de Sesión | Restricción temporal por intentos fallidos. |
| EnRecuperacion | Inicio de Sesión | Proceso temporal de recuperación de credencial. |

## Módulos disponibles

El catálogo compartido contiene claves y nombres de los módulos del proyecto. El Administrador escolar configura permisos sobre esas claves; Menú las utiliza para construir la navegación. La tabla usa la numeración documental existente como referencia, no como clave técnica definitiva.

| Referencia documental | Módulo |
|---|---|
| M2 | Inscripciones |
| M3 | Profesores |
| M4 | Asignaturas/Materias |
| M5 | Calendario de Exámenes |
| M10 | Periodo |
| M11 | Usuarios |
| M12 | Menú |

Las claves técnicas definitivas del catálogo requieren acuerdo con los equipos responsables.

# Glosario y abreviaturas

| Término | Definición |
|---|---|
| **Usuario** | Persona identificada por una cuenta del sistema. |
| **Cuenta de usuario** | Datos comunes y estado asociados a un Usuario. |
| **Rol** | Conjunto de permisos que puede asignarse a varias cuentas. |
| **Permiso** | Autorización R, W o X para un módulo o función. |
| **Módulo** | Parte del sistema que ofrece funciones propias. |
| **Permiso efectivo** | Permiso obtenido a través de los roles activos de la cuenta. |
| **Baja lógica** | Desactivación que conserva datos e historial. |
| **CU** | Caso de uso. |
| **RF** | Requerimiento funcional. |
| **RNF** | Requerimiento no funcional. |
| **UML** | Lenguaje Unificado de Modelado. |

# Requerimientos no funcionales

| ID | Categoría | Requerimiento |
|---|---|---|
| RNF-01 | Seguridad | Denegar permisos ausentes y verificar autorización en cada operación. |
| RNF-02 | Privacidad | No mostrar credenciales ni datos de perfiles ajenos al ámbito autorizado. |
| RNF-03 | Integridad | Conservar referencias históricas al deshabilitar una cuenta o retirar un rol. |
| RNF-04 | Usabilidad | Presentar roles, permisos y estados con nombres claros. |
| RNF-05 | Mantenimiento | Utilizar claves estables para integrar autorizaciones con los demás módulos. |
