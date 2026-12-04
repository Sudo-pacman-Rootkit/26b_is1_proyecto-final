# Módulo 12: Menú

> Equipo 4 · Documentación de nivel 1

# Tabla de contenido

- [Resumen](#resumen)
- [Definición del menú](#definición-del-menú)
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

El módulo de Menú organiza las opciones de navegación después de iniciar sesión. Muestra los módulos y funciones autorizados para cada usuario y comprueba el acceso antes de abrirlos.

# Definición del menú

El **menú** es la vista que reúne las opciones disponibles para una cuenta autenticada. Una **opción** conduce a un módulo o a una funcionalidad. Su presencia depende de la configuración de navegación y de los permisos efectivos del usuario.

`MenuNavegacion` es el componente de interfaz utilizado por Inicio de Sesión para cerrar la sesión; `VistaPanelPrincipal` es la pantalla inicial. En este modelo, `Menu` representa la estructura de navegación que ambas vistas muestran. No administra cuentas, roles ni credenciales.

# Datos y metadatos

Las opciones pueden definirse en la configuración del sistema; no se requiere una tabla propia para ellas.

| Dato | Tipo conceptual | Descripción | Regla o condición |
|---|---|---|---|
| Nombre del menú | Texto | Identifica la vista principal. | Se define en la configuración. |
| Clave del módulo | Texto | Relaciona una opción con el catálogo compartido. | Debe coincidir con la clave usada por Usuarios. |
| Clave de función | Texto | Distingue la operación de un módulo. | Debe corresponder a una función existente. |
| Título | Texto | Nombre visible de la opción. | Debe ser claro para el usuario. |
| Orden | INT | Posición de la opción en la vista. | Se define para presentar el menú. |
| Ruta | Texto | Destino de navegación. | No concede permiso por sí misma. |
| Activo | BOOLEAN | Indica si se presenta la opción. | Una opción inactiva no se muestra. |

La identidad y los permisos no se copian al Menú: se consultan en Inicio de Sesión y Usuarios.

# Objetivo y alcance

El objetivo es facilitar la navegación del usuario autenticado. El menú recibe su identidad y sesión de Inicio de Sesión, consulta a Usuarios los permisos efectivos y presenta las opciones permitidas.

Al seleccionar un módulo se exige X. Para consultar información se exige además R; para registrar o modificar se exige W y la validación del módulo correspondiente. El permiso se comprueba otra vez al abrir la ruta o ejecutar la operación, incluso si se intenta acceder sin utilizar el menú. Si la sesión expiró, se vuelve a Inicio de Sesión.

Menú no autentica, no concede permisos y no implementa las funciones académicas de los módulos.

# Requerimientos funcionales

Cada requerimiento corresponde al caso de uso con el mismo número. Visualizar módulos y opciones forma parte de la consulta y del acceso; no se duplica como caso de uso.

| ID | Caso de uso | Requerimiento |
|---|---|---|
| RF-01 | CU-01 Consultar menú principal | El menú muestra solo los módulos autorizados para la cuenta autenticada. |
| RF-02 | CU-02 Acceder a un módulo | El usuario abre un módulo autorizado y ve únicamente sus opciones permitidas. |
| RF-03 | CU-03 Acceder a una funcionalidad | Antes de abrir una función se vuelve a comprobar su permiso; el módulo correspondiente también valida la operación. |
| RF-04 | CU-04 Regresar al menú principal | El usuario vuelve al menú principal y obtiene las opciones permitidas en ese momento. |

# Actores

| Actor | ¿Qué representa? | Participación |
|---|---|---|
| **Usuario autenticado** | Alumno, Profesor, Coordinador académico, Administrador escolar u otro perfil con sesión vigente. | Consulta el menú, accede a opciones permitidas y regresa a la vista principal. |

La herencia de perfiles se muestra en el [diagrama general de actores](../architecture/diagrams/nivel-0-contexto/n0-sistema-actores.wsd). Todos pueden ver un menú, pero cada uno ve únicamente sus opciones autorizadas.

# Roles y permisos

**Permitido** significa que cualquier usuario autenticado puede iniciar el caso de uso, sujeto a la condición indicada. El Menú no asigna roles ni permisos.

| Caso de uso | Usuario autenticado | Condición |
|---|---|---|
| CU-01 Consultar menú principal | Permitido | Sesión vigente; solo opciones permitidas. |
| CU-02 Acceder a un módulo | Permitido | Permiso X para el módulo. |
| CU-03 Acceder a una funcionalidad | Permitido | Permiso para la función y validación del módulo correspondiente. |
| CU-04 Regresar al menú principal | Permitido | Sesión vigente; si expiró, regresar a Inicio de Sesión. |

| Permiso | Uso en la navegación |
|---|---|
| X | Abre el módulo o la función autorizada. |
| R | Permite consultar información dentro del módulo, junto con X. |
| W | Permite registrar o modificar dentro del módulo, junto con X. |

**Ejemplo: Asignaturas/Materias**

Las opciones disponibles dependen del rol y los permisos asignados a cada usuario.

| Actor | Opciones que muestra el Menú |
|---|---|
| Alumno | Consultar mapa curricular, avance curricular, asignaturas sugeridas, información de asignaturas, buscar y filtrar asignaturas y consultar temarios. |
| Profesor | Consultar mapa curricular, información de asignaturas, buscar y filtrar asignaturas y consultar temarios. |
| Coordinador académico | Consultar mapa curricular, información de asignaturas, buscar y filtrar asignaturas y consultar temarios; registrar, modificar, activar o desactivar asignaturas; definir datos académicos y seriación; gestionar plan y mapa curricular; registrar temarios. |

Este ejemplo ilustra opciones diferentes según el usuario. Ocultar una opción no sustituye la verificación de acceso del módulo.

## Ejemplo de navegación

El alumno inicia sesión y abre Asignaturas/Materias. El Menú consulta sus permisos y muestra el mapa curricular, el avance y los temarios; las funciones administrativas no aparecen. Si intenta abrir directamente Registrar asignatura, el módulo verifica la autorización y deniega la operación. Un coordinador académico abre el mismo módulo y ve, además de sus consultas, Registrar asignatura, Definir seriación y Gestionar plan de estudios. Cada operación vuelve a validarse en el módulo.

Si el Administrador escolar retira un rol, el Menú actualiza las opciones disponibles. Una opción desaparece cuando ningún otro rol activo conserva el permiso correspondiente.

# Diagrama de contexto

El contexto muestra cómo el Menú recibe identidad y permisos y abre el módulo seleccionado.

**Código fuente:** [Contexto del Menú](../architecture/diagrams/nivel-1-modulos/n1-menu-contexto.wsd)

![Contexto del Menú](../architecture/diagrams/nivel-1-modulos/n1-menu-contexto.png)

# Diagrama de casos de uso

Los casos de uso reúnen la consulta de opciones, el acceso y el regreso al menú principal.

**Código fuente:** [Casos de uso del Menú](../architecture/diagrams/nivel-1-modulos/n1-menu-dcu.wsd)

![Casos de uso del Menú](../architecture/diagrams/nivel-1-modulos/n1-menu-dcu.png)

# Diagramas de componentes

La vista general distingue la interfaz, la configuración de opciones y la consulta a Inicio de Sesión y Usuarios.

**Código fuente:** [Componentes del Menú](../architecture/diagrams/nivel-1-modulos/n1-menu-dco.wsd)

![Componentes del Menú](../architecture/diagrams/nivel-1-modulos/n1-menu-dco.png)

Cada diagrama identifica la interfaz y los módulos que comprueban la sesión y los permisos en el caso de uso.

## CU-01: Consultar menú principal

La interfaz consulta a Inicio de Sesión y a Usuarios para preparar las opciones visibles.

**Código fuente:** [Diagrama de componentes CU-01](../architecture/diagrams/nivel-1-modulos/n1-menu-dco-cu01.wsd)

![Diagrama de componentes CU-01](../architecture/diagrams/nivel-1-modulos/n1-menu-dco-cu01.png)

## CU-02: Acceder a un módulo

El Menú consulta la sesión y el permiso X antes de solicitar la apertura del módulo.

**Código fuente:** [Diagrama de componentes CU-02](../architecture/diagrams/nivel-1-modulos/n1-menu-dco-cu02.wsd)

![Diagrama de componentes CU-02](../architecture/diagrams/nivel-1-modulos/n1-menu-dco-cu02.png)

## CU-03: Acceder a una funcionalidad

El Menú consulta permisos y envía la solicitud al módulo que contiene la función.

**Código fuente:** [Diagrama de componentes CU-03](../architecture/diagrams/nivel-1-modulos/n1-menu-dco-cu03.wsd)

![Diagrama de componentes CU-03](../architecture/diagrams/nivel-1-modulos/n1-menu-dco-cu03.png)

## CU-04: Regresar al menú principal

La interfaz vuelve a consultar la sesión y los permisos al regresar a la vista principal.

**Código fuente:** [Diagrama de componentes CU-04](../architecture/diagrams/nivel-1-modulos/n1-menu-dco-cu04.wsd)

![Diagrama de componentes CU-04](../architecture/diagrams/nivel-1-modulos/n1-menu-dco-cu04.png)

# Diagramas de actividades

Cada diagrama de actividades sigue los pasos del usuario y las validaciones necesarias para mostrar o abrir opciones.

## CU-01: Consultar menú principal

El usuario abre el Menú; el sistema valida la sesión y muestra los módulos permitidos.

**Código fuente:** [Diagrama de actividades CU-01](../architecture/diagrams/nivel-1-modulos/n1-menu-dac-cu01.wsd)

![Diagrama de actividades CU-01](../architecture/diagrams/nivel-1-modulos/n1-menu-dac-cu01.png)

## CU-02: Acceder a un módulo

El usuario selecciona un módulo; el sistema comprueba X y el módulo valida la apertura.

**Código fuente:** [Diagrama de actividades CU-02](../architecture/diagrams/nivel-1-modulos/n1-menu-dac-cu02.wsd)

![Diagrama de actividades CU-02](../architecture/diagrams/nivel-1-modulos/n1-menu-dac-cu02.png)

## CU-03: Acceder a una funcionalidad

El usuario elige una función; el Menú y el módulo correspondiente comprueban el acceso.

**Código fuente:** [Diagrama de actividades CU-03](../architecture/diagrams/nivel-1-modulos/n1-menu-dac-cu03.wsd)

![Diagrama de actividades CU-03](../architecture/diagrams/nivel-1-modulos/n1-menu-dac-cu03.png)

## CU-04: Regresar al menú principal

El usuario regresa al Menú; el sistema actualiza las opciones según sus permisos vigentes.

**Código fuente:** [Diagrama de actividades CU-04](../architecture/diagrams/nivel-1-modulos/n1-menu-dac-cu04.wsd)

![Diagrama de actividades CU-04](../architecture/diagrams/nivel-1-modulos/n1-menu-dac-cu04.png)

# Diagramas de secuencia

Cada diagrama de secuencia muestra las solicitudes y respuestas entre el Menú, Inicio de Sesión y Usuarios; al abrir una opción participa también el módulo seleccionado.

## CU-01: Consultar menú principal

El Menú consulta la sesión y los permisos antes de responder con las opciones visibles.

**Código fuente:** [Diagrama de secuencia CU-01](../architecture/diagrams/nivel-1-modulos/n1-menu-dse-cu01.wsd)

![Diagrama de secuencia CU-01](../architecture/diagrams/nivel-1-modulos/n1-menu-dse-cu01.png)

## CU-02: Acceder a un módulo

El Menú consulta el permiso X, solicita abrir el módulo y recibe su respuesta.

**Código fuente:** [Diagrama de secuencia CU-02](../architecture/diagrams/nivel-1-modulos/n1-menu-dse-cu02.wsd)

![Diagrama de secuencia CU-02](../architecture/diagrams/nivel-1-modulos/n1-menu-dse-cu02.png)

## CU-03: Acceder a una funcionalidad

El Menú verifica el permiso, solicita la función y recibe la decisión del módulo.

**Código fuente:** [Diagrama de secuencia CU-03](../architecture/diagrams/nivel-1-modulos/n1-menu-dse-cu03.wsd)

![Diagrama de secuencia CU-03](../architecture/diagrams/nivel-1-modulos/n1-menu-dse-cu03.png)

## CU-04: Regresar al menú principal

El Menú comprueba la sesión, consulta los permisos actuales y devuelve la vista principal.

**Código fuente:** [Diagrama de secuencia CU-04](../architecture/diagrams/nivel-1-modulos/n1-menu-dse-cu04.wsd)

![Diagrama de secuencia CU-04](../architecture/diagrams/nivel-1-modulos/n1-menu-dse-cu04.png)

# Diagramas de estados

El diagrama muestra los estados de la vista de navegación de `Menu`: menú principal, opciones de un módulo, funcionalidad abierta y redirección cuando expira la sesión. Si se deniega el acceso, la vista permanece y muestra un aviso. Son cambios de pantalla, no estados persistentes ni nuevas entidades del modelo.

**Código fuente:** [Estados de la vista de Menú](../architecture/diagrams/nivel-1-modulos/n1-menu-des-vista.wsd)

![Estados de la vista de Menú](../architecture/diagrams/nivel-1-modulos/n1-menu-des-vista.png)

# Diagrama de clases

El modelo usa `Menu`, `OpcionMenu` y `Modulo` como configuración de navegación; Usuario y Permiso son referencias externas.

**Código fuente:** [Clases del Menú](../architecture/diagrams/nivel-1-modulos/n1-menu-dcl.wsd)

![Clases del Menú](../architecture/diagrams/nivel-1-modulos/n1-menu-dcl.png)

## Clases del módulo

| Clase | Descripción |
|---|---|
| `Menu` | Reúne las opciones disponibles para una vista. |
| `OpcionMenu` | Describe una opción de módulo o funcionalidad. |
| `Modulo` | Identifica un módulo del catálogo compartido. |

`Usuario`, `Rol` y `Permiso` pertenecen al módulo de Usuarios. El Menú solo consulta identidad y autorizaciones. `MenuNavegacion` y `VistaPanelPrincipal` son componentes de interfaz, no entidades persistentes.

## Relaciones entre clases

| Relación | Multiplicidad UML | Explicación |
|---|---|---|
| `Menu` — `OpcionMenu` | 1 a 0..* | Una vista agrupa las opciones configuradas. |
| `OpcionMenu` — `Modulo` | 0..* a 0..1 | Una opción puede representar un módulo o una función dentro de él. |
| `Menu` — `Usuario` / `Permiso` | Dependencia | La vista se calcula con la identidad y los permisos efectivos; no los almacena. |

## Operaciones del modelo

| Operación | Acción y resultado |
|---|---|
| `mostrarMenu()` | Presenta los módulos permitidos. |
| `consultarOpciones()` | Presenta funciones autorizadas del módulo elegido. |
| `consultarModulosDisponibles()` | Solicita a Usuarios los módulos con permiso X. |
| `verificarAcceso()` | Comprueba sesión y permiso antes de abrir una ruta. |
| `accederModulo()` | Abre el panel del módulo si está autorizado. |
| `regresarMenuPrincipal()` | Actualiza y muestra la vista principal. |

## Ejemplo de configuración

Los valores son ilustrativos. `M4` y `CU-01` son identificadores documentales de Asignaturas/Materias y Consultar mapa curricular; las claves técnicas definitivas del catálogo siguen por acordarse.

**Menu**

| Atributo | Valor |
|---|---|
| nombre | Menú principal |

**Modulo**

| Atributo | Valor |
|---|---|
| claveModulo | M4 |
| nombre | Asignaturas/Materias |

**OpcionMenu**

| Atributo | Valor |
|---|---|
| claveFuncion | CU-01 |
| titulo | Consultar mapa curricular |
| orden | 1 |
| ruta | Por definir; no se presenta una ruta implementada |
| activo | Verdadero |
| tipo | Funcionalidad |

La opción se relaciona con M4 mediante la configuración del Menú. Solo aparece si está activa y Usuarios informa que la cuenta tiene permiso para consultarla; el módulo confirma la autorización al abrirla.

# Diccionario de datos

El Menú no almacena cuentas, roles ni permisos. `Menu`, `OpcionMenu` y `Modulo` se definen como configuración de navegación, por lo que no se crean tablas persistentes ni un diccionario de campos de base de datos para este módulo. Los datos persistentes de autorización se describen en el módulo de Usuarios.

# Catálogos

El diagrama presenta los dos tipos de opción y la referencia al catálogo compartido de módulos.

**Código fuente:** [Configuración del Menú](../architecture/diagrams/nivel-1-modulos/n1-menu-catalogos.wsd)

![Configuración del Menú](../architecture/diagrams/nivel-1-modulos/n1-menu-catalogos.png)

## Tipo de opción

| Valor | Significado |
|---|---|
| Módulo | Abre el panel de un módulo autorizado. |
| Funcionalidad | Abre una operación autorizada del módulo. |

## Módulos disponibles

La lista de módulos y sus claves se obtiene del catálogo compartido utilizado por Usuarios. El Menú no crea otra lista de permisos. La configuración de una opción indica cómo se muestra; la autorización determina si puede abrirse.

# Glosario y abreviaturas

| Término | Definición |
|---|---|
| **Menú** | Vista que reúne opciones de navegación. |
| **Opción** | Enlace visible a un módulo o una función autorizada. |
| **Módulo** | Parte del sistema que ofrece funciones propias. |
| **Permiso efectivo** | Autorización R, W o X obtenida de los roles activos. |
| **Sesión** | Acceso autenticado administrado por Inicio de Sesión. |
| **CU** | Caso de uso. |
| **RF** | Requerimiento funcional. |
| **RNF** | Requerimiento no funcional. |
| **UML** | Lenguaje Unificado de Modelado. |

# Requerimientos no funcionales

| ID | Categoría | Requerimiento |
|---|---|---|
| RNF-01 | Seguridad | Revalidar permisos al abrir rutas; no depender solo de ocultar opciones. |
| RNF-02 | Usabilidad | Mostrar nombres claros y permitir regresar al menú principal. |
| RNF-03 | Integridad | Actualizar opciones cuando cambien permisos o expire la sesión. |
| RNF-04 | Mantenimiento | Utilizar las mismas claves de módulo y función que Usuarios. |
