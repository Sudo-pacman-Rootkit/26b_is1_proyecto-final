# Propuesta de acuerdos del módulo Profesores

**Estado:** pendiente de validación por los equipos responsables.

La ficha desarrolla los acuerdos pendientes de los bloques [A](bloque_a.md), [B](bloque_b.md) y [C](bloque_c.md). Los identificadores de casos y requisitos son los de la [ficha de Profesores](../m3-profesores.md). Cada propuesta indica quién debe validarla y cómo comprobarla.

## Cuenta y perfil propio

| Tema | Regla propuesta | Quién valida |
|---|---|---|
| Identidad y vínculo | Inicio de sesión identifica la cuenta autenticada mediante una clave interna estable. Profesores conserva el vínculo explícito entre esa clave y el identificador docente. Cada cuenta de profesor apunta como máximo a un registro y cada registro admite como máximo una cuenta vinculada. El administrador escolar verifica el vínculo antes de habilitar el acceso al perfil. | E1 y E3. Confirmar de dónde se obtiene la clave y quién atiende altas y correcciones del vínculo. |
| Acceso al perfil | En CU-05 y CU-06 el sistema resuelve el registro desde la sesión y verifica el rol de Profesor y el estado activo del registro. Una cuenta sin vínculo o un vínculo a un registro inexistente bloquean el acceso y se distinguen para soporte. Cambiar el correo de acceso conserva el vínculo existente. | E1 y E3. Confirmar el comportamiento con una sesión en curso y cuentas con más de un rol. |
| Campos editables | En CU-06 el profesor puede actualizar su teléfono de contacto. Nombre, apellidos y especialidad quedan bajo control administrativo. El identificador interno permanece estable y el estado se modifica mediante su operación correspondiente. E1 y E3 deben confirmar si el correo de la ficha es el mismo correo institucional de acceso y quién lo mantiene. | E1 y E3. Confirmar la lista de campos, la responsabilidad sobre el correo y el formato de teléfono. |

La propuesta toma como base la gestión de sesiones y credenciales de [Inicio de sesión](../m1-inicio-sesion.md), y las reglas de perfil propio de [CU-05](cu-05-perfil.md) y [CU-06](cu-06-actualizar.md).

## Duplicados y baja lógica

**Reglas de diseño de Profesores.** Los módulos vinculados conservan la responsabilidad sobre sus asignaciones y trámites.

| Regla | Comportamiento |
|---|---|
| Duplicados en CU-01 y CU-03 | Rechazar si otro registro, incluso dado de baja, usa el mismo identificador docente o correo institucional. Para comparar el correo, quitar espacios de los extremos y usar minúsculas. En CU-03 excluir el registro que se está editando. Si falla la consulta de unicidad, detener el guardado. |
| Datos del alta | El módulo genera un identificador interno único e inmutable. Nombre, al menos un apellido y correo institucional son obligatorios. Teléfono y especialidad son opcionales. |
| Baja en CU-04 | El administrador consulta impedimentos en Aulas y grupos, Calendario de exámenes y Calificaciones. Un grupo o examen vigente o futuro, un acta o revisión sin resolver, o una comprobación inconclusa detienen la baja. Se conserva el estado activo y se informa el impedimento. Cada módulo resuelve sus pendientes. |
| Resultado de la baja | Al confirmar, comprobar otra vez los impedimentos. La baja conserva el registro, su vínculo y sus referencias históricas. Bloquea el perfil docente y las nuevas asignaciones. Las asignaciones vuelven a comprobar que el profesor esté activo al guardar. Una baja repetida informa el estado existente. |
| Consulta posterior | El administrador puede consultar registros dados de baja con un filtro explícito. CU-03 y CU-06 solo permiten editar registros activos. |

## Escenarios para validar

| Escenario | Resultado esperado |
|---|---|
| Un profesor activo cambia su teléfono con una sesión válida. | Se actualiza el teléfono del perfil asociado. |
| La sesión intenta consultar otro registro o cambiar el correo institucional. | Se rechaza la operación sin modificar datos. |
| El correo coincide con el de otro registro, aunque esté dado de baja. | El módulo bloquea el guardado. El correo del propio registro puede conservarse. |
| Se intenta dar de baja a un docente con un grupo, examen o acta pendiente. | Control Escolar recibe el impedimento y el registro conserva su estado. |
| Se da de baja a un docente cuyas asignaciones se resolvieron. | El registro queda dado de baja, se excluye de nuevas asignaciones y sigue visible en la consulta histórica autorizada. |

[Equipos responsables](../../../teams-info.md).
