# Módulo 3: Profesores

## Equipo 3

## 1. Resumen

El Módulo de Profesores se encarga de gestionar la información de los docentes de la institución dentro del sistema. Permite al administrador escolar registrar, consultar, modificar y dar de baja profesores, y permite a cada profesor consultar su propio perfil y mantener actualizados sus datos personales.

Este módulo funciona como fuente de información de los docentes para el resto del sistema (por ejemplo, para asignarlos a grupos o materias). (*)

## 2. Objetivo y Alcance

### Objetivo
Centralizar y mantener actualizado el registro de profesores de la institución, garantizando que su información sea consistente, accesible para quien corresponda y protegida frente a modificaciones no autorizadas.

### Alcance

**Incluye:**
- Alta, consulta, modificación y baja (lógica) de profesores por parte del administrador escolar.
- Consulta del perfil propio por parte del profesor.
- Actualización de datos personales y de contacto por parte del profesor.

**No incluye:**
- Asignación de profesores a grupos, materias u horarios (corresponde a otros módulos). (*)
- Captura de calificaciones o asistencia.
- Gestión de nómina o contratación.
- Autenticación y gestión de cuentas de usuario (se asume resuelta por otro módulo). (*)

## 3. Requerimientos funcionales

| ID | Requerimiento | Actor |
|---|---|---|
| RF-01 | El sistema debe permitir registrar un nuevo profesor capturando sus datos básicos (nombre, apellidos, correo, teléfono, especialidad). (*) | Administrador escolar |
| RF-02 | El sistema debe validar que no se registren profesores duplicados (por correo o identificador). (*) | Administrador escolar |
| RF-03 | El sistema debe permitir consultar el listado de profesores, con búsqueda por nombre o identificador. | Administrador escolar |
| RF-04 | El sistema debe permitir modificar los datos de un profesor registrado. | Administrador escolar |
| RF-05 | El sistema debe permitir dar de baja a un profesor, conservando su historial en el sistema. | Administrador escolar |
| RF-06 | El sistema debe permitir al profesor consultar su perfil propio. | Profesor |
| RF-07 | El sistema debe permitir al profesor actualizar los datos personales autorizados. En la primera versión, se habilita el teléfono de contacto. | Profesor |
| RF-08 | El sistema debe mostrar un mensaje de confirmación o error tras cada operación de registro, modificación o baja. | Ambos |

## 4. Actores

| Actor | Descripción | Acciones principales |
|---|---|---|
| Administrador escolar | Personal administrativo responsable de gestionar la plantilla docente en el sistema. | Registrar profesor, consultar profesores, modificar datos del profesor, dar de baja profesor. |
| Profesor | Docente de la institución registrado en el sistema. | Consultar perfil propio, actualizar datos personales. |

## 5. Diagrama de casos de uso

### Código fuente UML

[Código fuente UML de los casos de uso](../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dcu.wsd)

### Imagen

![Diagrama de casos de uso - Módulo Profesores](../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dcu.png)

### Descripción de casos de uso

| ID | Caso de uso | Actor | Descripción |
|---|---|---|---|
| CU-01 | Registrar profesor | Administrador escolar | Da de alta a un nuevo profesor con sus datos básicos. |
| CU-02 | Consultar profesores | Administrador escolar | Muestra el listado de profesores y permite buscar y ver el detalle de uno. |
| CU-03 | Modificar datos del profesor | Administrador escolar | Edita la información de un profesor ya registrado. |
| CU-04 | Dar de baja profesor | Administrador escolar | Desactiva a un profesor sin borrar su historial. |
| CU-05 | Consultar perfil propio | Profesor | Permite al profesor ver su información registrada. |
| CU-06 | Actualizar datos personales | Profesor | Permite al profesor actualizar su teléfono de contacto. |

## 6. Glosario y Abreviaturas

| Término | Definición |
|---|---|
| Profesor | Docente de la institución registrado en el sistema. |
| Administrador escolar | Usuario con permisos para gestionar la información de los profesores. |
| Alta | Registro de un nuevo profesor en el sistema. |
| Baja | Desactivación de un profesor; sus datos se conservan como historial. |
| Perfil | Conjunto de datos personales y de contacto de un profesor. |
| Caso de uso | Descripción de una interacción entre un actor y el sistema para lograr un objetivo. |
| RF | Requerimiento funcional. |
| RNF | Requerimiento no funcional. |
| UC | Use case (caso de uso). |
| UML | Unified Modeling Language (Lenguaje Unificado de Modelado). |

## 7. Requerimientos No funcionales

| ID | Categoría | Requerimiento |
|---|---|---|
| RNF-01 | Seguridad | Solo el administrador escolar puede registrar, modificar o dar de baja profesores. |
| RNF-02 | Seguridad | Un profesor solo puede consultar y modificar su propio perfil, nunca el de otros. |
| RNF-03 | Usabilidad | Las operaciones principales deben poder realizarse en pocos pasos, con mensajes claros de error y confirmación. |
| RNF-04 | Rendimiento | La consulta del listado de profesores debe responder en menos de 3 segundos. (*) |
| RNF-05 | Integridad | Los datos de profesores dados de baja deben conservarse; no se eliminan físicamente. |
| RNF-06 | Privacidad | Los datos personales de los profesores deben tratarse de forma confidencial. |
| RNF-07 | Disponibilidad | El módulo debe estar disponible durante el horario de operación de la institución. (*) |

## 8. Modelado detallado

### Fichas de los seis casos de uso

Cada ficha documenta su flujo, resultado y alternativas. Incluye fuentes `.wsd` e imágenes `.png`.

| Caso de uso | Ficha |
|---|---|
| CU-01. Registrar profesor | [Ficha CU-01](profesores/cu-01-registrar.md) |
| CU-02. Consultar profesores | [Ficha CU-02](profesores/cu-02-consultar.md) |
| CU-03. Modificar datos del profesor | [Ficha CU-03](profesores/cu-03-modificar.md) |
| CU-04. Dar de baja profesor | [Ficha CU-04](profesores/cu-04-baja.md) |
| CU-05. Consultar perfil propio | [Ficha CU-05](profesores/cu-05-perfil.md) |
| CU-06. Actualizar datos personales | [Ficha CU-06](profesores/cu-06-actualizar.md) |

Contexto y acuerdos por bloque

La [propuesta de acuerdos](profesores/acuerdos.md) reúne las reglas y escenarios que requieren validación sobre cuenta, perfil, duplicados y baja lógica.

- [Bloque A. Registro y consulta](profesores/bloque_a.md)
- [Bloque B. Modificación y baja lógica](profesores/bloque_b.md)
- [Bloque C. Consulta y actualización del perfil propio](profesores/bloque_c.md)

Los diagramas del bloque C se muestran a continuación con el enlace a su fuente UML. La [documentación complementaria del bloque C](profesores/bloque_c.md) desarrolla las condiciones y alternativas. Las secuencias representan responsabilidades lógicas propuestas, no servicios implementados.

### CU-05. Consultar perfil propio

**Actor:** Profesor. **Requisitos de origen:** RF-06 y RNF-02.

El perfil consultado se obtiene de la identidad de la sesión; no se acepta un identificador libre de otro profesor. Se distinguen acceso no autorizado, cuenta sin vínculo, vínculo sin registro y fallo de lectura.

#### Diagrama de secuencia

[Código fuente UML de la secuencia de CU-05](../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dse-cu05.wsd)

![CU-05: secuencia para consultar el perfil propio](../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dse-cu05.png)

#### Diagrama de actividades

[Código fuente UML de las actividades de CU-05](../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dac-cu05.wsd)

![CU-05: actividades para consultar el perfil propio](../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dac-cu05.png)

### CU-06. Actualizar datos personales

**Actor:** Profesor. **Requisitos de origen:** RF-07, RF-08 y RNF-02.

La actualización se aplica únicamente al perfil vinculado a la sesión y a sus campos autorizados. Los diagramas contemplan teléfonos inválidos, campos restringidos, perfiles inactivos y fallos de lectura o guardado; una operación no confirmada no se presenta como exitosa.

#### Diagrama de secuencia

[Código fuente UML de la secuencia de CU-06](../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dse-cu06.wsd)

![CU-06: secuencia para actualizar los datos personales](../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dse-cu06.png)

#### Diagrama de actividades

[Código fuente UML de las actividades de CU-06](../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dac-cu06.wsd)

![CU-06: actividades para actualizar los datos personales](../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dac-cu06.png)

### Vínculo y permisos del perfil docente

Inicio de sesión entrega la identidad autenticada. Profesores resuelve un vínculo único entre el identificador interno de la cuenta y el del profesor. Se exige un registro docente activo. La aplicación no recibe del usuario el identificador del profesor. CU-05 consulta el registro propio y CU-06 permite actualizar su teléfono. CU-03 mantiene la edición administrativa. La baja bloquea las dos operaciones del perfil y conserva el historial.

Inicio de sesión entrega `idUsuario` desde la sesión validada. El Administrador escolar confirma el alta del vínculo después de verificar la cuenta y el registro docente. El bloque B aplica las mismas reglas compartidas de actualización. [Consultar la integración en Inicio de sesión](m1-inicio-sesion.md#integración-con-el-perfil-docente).

## 9. Diagramas de componentes y clases de M3

### Diagrama de componentes

El DCO presenta responsabilidades lógicas del módulo y su dependencia con el acceso compartido. No describe componentes implementados ni fija tecnología.

[Código fuente WSD del DCO](../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dco.wsd)

![DCO del módulo Profesores](../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dco.png)

### Diagrama de clases

El DCL presenta la clase Profesor y referencias a conceptos de otros módulos. Las asociaciones con signo de interrogación son hipótesis de integración que requieren acuerdo.

[Código fuente WSD del DCL](../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dcl.wsd)

![DCL del módulo Profesores](../architecture/diagrams/nivel-1-modulos/n1-m3-profesores-dcl.png)

## 10. Dato principal, metadatos y reglas

El dato principal es el registro de Profesor. Esta tabla describe los datos del alcance y los acuerdos que aún afectan su uso.

| Dato | Uso | Condición o acuerdo |
|---|---|---|
| Identificador del registro | Distinguir al profesor en consultas y referencias | Acordar la clave y su relación con el vínculo de cuenta. |
| Nombre y apellidos | Identificación y consulta de profesores | Acordar formato y obligatoriedad. |
| Correo y teléfono | Datos de contacto del registro | El docente edita su teléfono de contacto. El correo institucional se gestiona desde la cuenta. La unicidad de correo e identificador se comprueba en las operaciones que modifican esos datos. |
| Especialidad | Dato descriptivo del docente | Acordar catálogo u origen del dato, si aplica. |
| Estado del registro | Distinguir registro activo y baja lógica | La baja conserva el historial. Acordar los efectos sobre referencias externas y las operaciones posteriores permitidas. |
| Vínculo de cuenta con el registro | Resolver el perfil propio desde la sesión | Validar la relación con el equipo de acceso compartido. |

Los elementos marcados con (*) en alcance y requisitos requieren validación. Los tiempos de respuesta, los horarios de disponibilidad y el criterio exacto de duplicidad necesitan confirmación.

## Referencias de las aportaciones

- [PR #70. Modificación y baja lógica](https://github.com/wichis/26b_is1_proyecto-final/pull/70)
- [PR #85. Correcciones de registro y consulta](https://github.com/wichis/26b_is1_proyecto-final/pull/85)
- [PR #3 del fork. Imágenes corregidas de Profesores](https://github.com/Sudo-pacman-Rootkit/26b_is1_proyecto-final/pull/3)
